# 使用 Go 編寫 PHP 擴充功能

透過 FrankenPHP，您可以**使用 Go 編寫 PHP 擴充功能**，這讓您能夠建立可以直接從 PHP 呼叫的**高效能原生函式**。您的應用程式可以利用任何現有或新的 Go 函式庫，以及**直接從 PHP 程式碼中**使用著名的 **goroutine 並行模型**。

編寫 PHP 擴充功能通常使用 C 完成，但透過一些額外的工作，也可以使用其他語言編寫。PHP 擴充功能讓您能夠利用低階語言的強大功能來擴展 PHP 的功能，例如新增原生函式或最佳化特定操作。

得益於 Caddy 模組，您可以使用 Go 編寫 PHP 擴充功能，並快速將它們整合到 FrankenPHP 中。

## 兩種方法

FrankenPHP 提供兩種在 Go 中建立 PHP 擴充功能的方式：

1. **使用擴充功能產生器** - 建議的方法，為大多數使用情境產生所有必要的樣板程式碼，讓您專注於編寫 Go 程式碼
2. **手動實作** - 對於進階使用情境，完全控制擴充功能結構

我們將從產生器方法開始，因為這是最簡單的入門方式，然後展示手動實作，供那些需要完全控制的人使用。

## 使用擴充功能產生器

FrankenPHP 捆綁了一個工具，讓您**只需使用 Go 就能建立 PHP 擴充功能**。**無需編寫 C 程式碼**或直接使用 CGO：FrankenPHP 還包含一個**公共類型 API**，幫助您使用 Go 編寫擴充功能，而無需擔心 **PHP/C 和 Go 之間的類型轉換**。

> [!TIP]
> 如果您想了解如何從頭開始在 Go 中編寫擴充功能，可以閱讀下面的手動實作部分，該部分演示如何在不使用產生器的情況下在 Go 中編寫 PHP 擴充功能。

請記住，此工具**不是一個完整的擴充功能產生器**。它旨在幫助您在 Go 中編寫簡單的擴充功能，但它不提供 PHP 擴充功能的最進階功能。如果您需要編寫更**複雜和最佳化**的擴充功能，您可能需要編寫一些 C 程式碼或直接使用 CGO。

### 先決條件

如下面的手動實作部分所述，您需要[取得 PHP 原始碼](https://www.php.net/downloads.php)並建立一個新的 Go 模組。

#### 建立新模組並取得 PHP 原始碼

在 Go 中編寫 PHP 擴充功能的第一步是建立一個新的 Go 模組。您可以使用以下指令：

```console
go mod init example.com/example
```

第二步是[取得 PHP 原始碼](https://www.php.net/downloads.php)以進行下一步。一旦您擁有它們，請將它們解壓縮到您選擇的目錄中，而不是您的 Go 模組內：

```console
tar xf php-*
```

### 編寫擴充功能

現在一切都已設定好，可以在 Go 中編寫您的原生函式了。建立一個名為 `stringext.go` 的新檔案。我們的第一個函式將接受一個字串作為參數、重複次數和一個布林值來指示是否反轉字串，並返回結果字串。這應該看起來像這樣：

```go
package example

// #include <Zend/zend_types.h>
import "C"
import (
    "strings"
	"unsafe"

	"github.com/dunglas/frankenphp"
)

//export_php:function repeat_this(string $str, int $count, bool $reverse): string
func repeat_this(s *C.zend_string, count int64, reverse bool) unsafe.Pointer {
    str := frankenphp.GoString(unsafe.Pointer(s))

    result := strings.Repeat(str, int(count))
    if reverse {
        runes := []rune(result)
        for i, j := 0, len(runes)-1; i < j; i, j = i+1, j-1 {
            runes[i], runes[j] = runes[j], runes[i]
        }
        result = string(runes)
    }

    return frankenphp.PHPString(result, false)
}
```

這裡有兩件重要的事情需要注意：

- 指令註解 `//export_php:function` 定義了 PHP 中的函式簽章。這是產生器如何知道使用正確的參數和返回類型產生 PHP 函式的方式；
- 函式必須返回 `unsafe.Pointer`。FrankenPHP 提供了一個 API 來幫助您在 C 和 Go 之間進行類型轉換。

雖然第一點不言而喻，但第二點可能更難理解。讓我們在下一節中深入探討類型轉換。

### 類型轉換

雖然某些變數類型在 C/PHP 和 Go 之間具有相同的記憶體表示，但某些類型需要更多邏輯才能直接使用。這可能是編寫擴充功能時最困難的部分，因為它需要了解 Zend 引擎的內部結構以及變數在 PHP 中的內部儲存方式。
此表總結了您需要知道的內容：

| PHP 類型           | Go 類型                       | 直接轉換 | C 到 Go 輔助函式                  | Go 到 C 輔助函式               | 類別方法支援 |
| ------------------ | ----------------------------- | -------- | --------------------------------- | ------------------------------ | ------------ |
| `int`              | `int64`                       | ✅       | -                                 | -                              | ✅           |
| `?int`             | `*int64`                      | ✅       | -                                 | -                              | ✅           |
| `float`            | `float64`                     | ✅       | -                                 | -                              | ✅           |
| `?float`           | `*float64`                    | ✅       | -                                 | -                              | ✅           |
| `bool`             | `bool`                        | ✅       | -                                 | -                              | ✅           |
| `?bool`            | `*bool`                       | ✅       | -                                 | -                              | ✅           |
| `string`/`?string` | `*C.zend_string`              | ❌       | `frankenphp.GoString()`           | `frankenphp.PHPString()`       | ✅           |
| `array`            | `frankenphp.AssociativeArray` | ❌       | `frankenphp.GoAssociativeArray()` | `frankenphp.PHPAssociativeArray()` | ✅       |
| `array`            | `map[string]any`              | ❌       | `frankenphp.GoMap()`              | `frankenphp.PHPMap()`          | ✅           |
| `array`            | `[]any`                       | ❌       | `frankenphp.GoPackedArray()`      | `frankenphp.PHPPackedArray()`  | ✅           |
| `mixed`            | `any`                         | ❌       | `GoValue()`                       | `PHPValue()`                   | ❌           |
| `object`           | `struct`                      | ❌       | _尚未實作_                        | _尚未實作_                     | ❌           |

> [!NOTE]
>
> 此表尚不完整，將隨著 FrankenPHP 類型 API 變得更完整而完成。
>
> 特別是對於類別方法，目前支援基本類型和陣列。物件尚不能用作方法參數或返回類型。

如果您參考上一節的程式碼片段，您可以看到輔助函式用於轉換第一個參數和返回值。我們的 `repeat_this()` 函式的第二和第三個參數不需要轉換，因為底層類型的記憶體表示對於 C 和 Go 都是相同的。

#### 使用陣列

FrankenPHP 透過 `frankenphp.AssociativeArray` 或直接轉換為 map 或 slice 提供對 PHP 陣列的原生支援。

`AssociativeArray` 表示一個[雜湊表](https://en.wikipedia.org/wiki/Hash_table)，由 `Map: map[string]any` 欄位和可選的 `Order: []string` 欄位組成（與 PHP「關聯陣列」不同，Go map 不是有序的）。

如果不需要順序或關聯，也可以直接轉換為 slice `[]any` 或無序 map `map[string]any`。

**在 Go 中建立和操作陣列：**

```go
package example

// #include <Zend/zend_types.h>
import "C"
import (
    "unsafe"

    "github.com/dunglas/frankenphp"
)

// export_php:function process_data_ordered(array $input): array
func process_data_ordered_map(arr *C.zval) unsafe.Pointer {
	// 將 PHP 關聯陣列轉換為 Go 同時保持順序
	associativeArray, err := frankenphp.GoAssociativeArray[any](unsafe.Pointer(arr))
    if err != nil {
        // 處理錯誤
    }

	// 按順序循環條目
	for _, key := range associativeArray.Order {
		value, _ = associativeArray.Map[key]
		// 對 key 和 value 做一些事情
	}

	// 返回有序陣列
	// 如果 'Order' 不為空，則只會尊重 'Order' 中的鍵值對
	return frankenphp.PHPAssociativeArray[string](frankenphp.AssociativeArray[string]{
		Map: map[string]string{
			"key1": "value1",
			"key2": "value2",
		},
		Order: []string{"key1", "key2"},
	})
}

// export_php:function process_data_unordered(array $input): array
func process_data_unordered_map(arr *C.zval) unsafe.Pointer {
	// 將 PHP 關聯陣列轉換為 Go map 而不保持順序
	// 忽略順序將更有效率
	goMap, err := frankenphp.GoMap[any](unsafe.Pointer(arr))
    if err != nil {
        // 處理錯誤
    }

	// 以無特定順序循環條目
	for key, value := range goMap {
		// 對 key 和 value 做一些事情
	}

	// 返回無序陣列
	return frankenphp.PHPMap(map[string]string {
		"key1": "value1",
		"key2": "value2",
	})
}

// export_php:function process_data_packed(array $input): array
func process_data_packed(arr *C.zval) unsafe.Pointer {
	// 將 PHP 打包陣列轉換為 Go
	goSlice, err := frankenphp.GoPackedArray(unsafe.Pointer(arr))
    if err != nil {
        // 處理錯誤
    }

	// 按順序循環 slice
	for index, value := range goSlice {
		// 對 index 和 value 做一些事情
	}

	// 返回打包陣列
	return frankenphp.PHPPackedArray([]string{"value1", "value2", "value3"})
}
```

**陣列轉換的主要功能：**

- **有序鍵值對** - 選擇保持關聯陣列的順序
- **針對多種情況最佳化** - 選擇放棄順序以獲得更好的效能或直接轉換為 slice
- **自動列表偵測** - 轉換為 PHP 時，自動偵測陣列應該是打包列表還是雜湊表
- **巢狀陣列** - 陣列可以巢狀，並將自動轉換所有支援的類型（`int64`、`float64`、`string`、`bool`、`nil`、`AssociativeArray`、`map[string]any`、`[]any`）
- **不支援物件** - 目前，只有純量類型和陣列可以用作值。提供物件將導致 PHP 陣列中的 `null` 值。

##### 可用方法：打包和關聯

- `frankenphp.PHPAssociativeArray(arr frankenphp.AssociativeArray) unsafe.Pointer` - 轉換為具有鍵值對的有序 PHP 陣列
- `frankenphp.PHPMap(arr map[string]any) unsafe.Pointer` - 將 map 轉換為具有鍵值對的無序 PHP 陣列
- `frankenphp.PHPPackedArray(slice []any) unsafe.Pointer` - 將 slice 轉換為僅具有索引值的 PHP 打包陣列
- `frankenphp.GoAssociativeArray(arr unsafe.Pointer, ordered bool) frankenphp.AssociativeArray` - 將 PHP 陣列轉換為有序的 Go `AssociativeArray`（帶順序的 map）
- `frankenphp.GoMap(arr unsafe.Pointer) map[string]any` - 將 PHP 陣列轉換為無序的 Go map
- `frankenphp.GoPackedArray(arr unsafe.Pointer) []any` - 將 PHP 陣列轉換為 Go slice

### 宣告原生 PHP 類別

產生器支援將**不透明類別**宣告為 Go 結構，可用於建立 PHP 物件。您可以使用 `//export_php:class` 指令註解來定義 PHP 類別。例如：

```go
package example

//export_php:class User
type UserStruct struct {
    Name string
    Age  int
}
```

#### 什麼是不透明類別？

**不透明類別**是指內部結構（屬性）對 PHP 程式碼隱藏的類別。這意味著：

- **無直接屬性存取**：您無法直接從 PHP 讀取或寫入屬性（`$user->name` 將不起作用）
- **僅方法介面** - 所有互動必須透過您定義的方法進行
- **更好的封裝** - 內部資料結構完全由 Go 程式碼控制
- **類型安全** - 沒有 PHP 程式碼使用錯誤類型破壞內部狀態的風險
- **更清晰的 API** - 強制設計適當的公共介面

這種方法提供了更好的封裝，並防止 PHP 程式碼意外破壞 Go 物件的內部狀態。與物件的所有互動都必須透過您明確定義的方法進行。

#### 向類別新增方法

由於屬性無法直接存取，您**必須定義方法**才能與不透明類別互動。使用 `//export_php:method` 指令來定義行為：

```go
package example

// #include <Zend/zend_types.h>
import "C"
import (
    "unsafe"

    "github.com/dunglas/frankenphp"
)

//export_php:class User
type UserStruct struct {
    Name string
    Age  int
}

//export_php:method User::getName(): string
func (us *UserStruct) GetUserName() unsafe.Pointer {
    return frankenphp.PHPString(us.Name, false)
}

//export_php:method User::setAge(int $age): void
func (us *UserStruct) SetUserAge(age int64) {
    us.Age = int(age)
}

//export_php:method User::getAge(): int
func (us *UserStruct) GetUserAge() int64 {
    return int64(us.Age)
}

//export_php:method User::setNamePrefix(string $prefix = "User"): void
func (us *UserStruct) SetNamePrefix(prefix *C.zend_string) {
    us.Name = frankenphp.GoString(unsafe.Pointer(prefix)) + ": " + us.Name
}
```

#### 可空參數

產生器支援使用 PHP 簽章中的 `?` 前綴的可空參數。當參數可空時，它在您的 Go 函式中變成指標，讓您可以檢查該值在 PHP 中是否為 `null`：

```go
package example

// #include <Zend/zend_types.h>
import "C"
import (
	"unsafe"

	"github.com/dunglas/frankenphp"
)

//export_php:method User::updateInfo(?string $name, ?int $age, ?bool $active): void
func (us *UserStruct) UpdateInfo(name *C.zend_string, age *int64, active *bool) {
    // 檢查是否提供了名稱（非 null）
    if name != nil {
        us.Name = frankenphp.GoString(unsafe.Pointer(name))
    }

    // 檢查是否提供了年齡（非 null）
    if age != nil {
        us.Age = int(*age)
    }

    // 檢查是否提供了 active（非 null）
    if active != nil {
        us.Active = *active
    }
}
```

**關於可空參數的要點：**

- **可空基本類型**（`?int`、`?float`、`?bool`）在 Go 中變成指標（`*int64`、`*float64`、`*bool`）
- **可空字串**（`?string`）保持為 `*C.zend_string` 但可以為 `nil`
- **在解除引用指標值之前檢查 `nil`**
- **PHP `null` 變成 Go `nil`** - 當 PHP 傳遞 `null` 時，您的 Go 函式接收 `nil` 指標

> [!WARNING]
>
> 目前，類別方法有以下限制。**不支援物件**作為參數類型或返回類型。**完全支援陣列**作為參數和返回類型。支援的類型：`string`、`int`、`float`、`bool`、`array` 和 `void`（用於返回類型）。**完全支援可空參數類型**用於所有純量類型（`?string`、`?int`、`?float`、`?bool`）。

產生擴充功能後，您將被允許在 PHP 中使用該類別及其方法。請注意，您**無法直接存取屬性**：

```php
<?php

$user = new User();

// ✅ 這有效 - 使用方法
$user->setAge(25);
echo $user->getName();           // 輸出：（空，預設值）
echo $user->getAge();            // 輸出：25
$user->setNamePrefix("Employee");

// ✅ 這也有效 - 可空參數
$user->updateInfo("John", 30, true);        // 提供所有參數
$user->updateInfo("Jane", null, false);     // Age 為 null
$user->updateInfo(null, 25, null);          // Name 和 active 為 null

// ❌ 這不會起作用 - 直接屬性存取
// echo $user->name;             // 錯誤：無法存取私有屬性
// $user->age = 30;              // 錯誤：無法存取私有屬性
```

這種設計確保您的 Go 程式碼完全控制如何存取和修改物件的狀態，提供更好的封裝和類型安全性。

### 宣告常數

產生器支援使用兩個指令將 Go 常數匯出到 PHP：`//export_php:const` 用於全域常數，`//export_php:classconst` 用於類別常數。這允許您在 Go 和 PHP 程式碼之間共享配置值、狀態代碼和其他常數。

#### 全域常數

使用 `//export_php:const` 指令建立全域 PHP 常數：

```go
package example

//export_php:const
const MAX_CONNECTIONS = 100

//export_php:const
const API_VERSION = "1.2.3"

//export_php:const
const STATUS_OK = iota

//export_php:const
const STATUS_ERROR = iota
```

#### 類別常數

使用 `//export_php:classconst ClassName` 指令建立屬於特定 PHP 類別的常數：

```go
package example

//export_php:classconst User
const STATUS_ACTIVE = 1

//export_php:classconst User
const STATUS_INACTIVE = 0

//export_php:classconst User
const ROLE_ADMIN = "admin"

//export_php:classconst Order
const STATE_PENDING = iota

//export_php:classconst Order
const STATE_PROCESSING = iota

//export_php:classconst Order
const STATE_COMPLETED = iota
```

類別常數可在 PHP 中使用類別名稱範圍存取：

```php
<?php

// 全域常數
echo MAX_CONNECTIONS;    // 100
echo API_VERSION;        // "1.2.3"

// 類別常數
echo User::STATUS_ACTIVE;    // 1
echo User::ROLE_ADMIN;       // "admin"
echo Order::STATE_PENDING;   // 0
```

該指令支援各種值類型，包括字串、整數、布林值、浮點數和 iota 常數。使用 `iota` 時，產生器會自動分配順序值（0、1、2 等）。全域常數在您的 PHP 程式碼中作為全域常數可用，而類別常數使用公共可見性範圍限定到各自的類別。使用整數時，支援不同的可能表示法（二進制、十六進制、八進制），並按原樣傾印到 PHP 存根檔案中。

您可以像在 Go 程式碼中習慣的那樣使用常數。例如，讓我們採用我們之前宣告的 `repeat_this()` 函式並將最後一個參數更改為整數：

```go
package example

// #include <Zend/zend_types.h>
import "C"
import (
	"strings"
	"unsafe"

	"github.com/dunglas/frankenphp"
)

//export_php:const
const STR_REVERSE = iota

//export_php:const
const STR_NORMAL = iota

//export_php:classconst StringProcessor
const MODE_LOWERCASE = 1

//export_php:classconst StringProcessor
const MODE_UPPERCASE = 2

//export_php:function repeat_this(string $str, int $count, int $mode): string
func repeat_this(s *C.zend_string, count int64, mode int) unsafe.Pointer {
	str := frankenphp.GoString(unsafe.Pointer(s))

	result := strings.Repeat(str, int(count))
	if mode == STR_REVERSE {
		// 反轉字串
	}

	if mode == STR_NORMAL {
		// 不執行任何操作，只是為了展示常數
	}

	return frankenphp.PHPString(result, false)
}

//export_php:class StringProcessor
type StringProcessorStruct struct {
	// 內部欄位
}

//export_php:method StringProcessor::process(string $input, int $mode): string
func (sp *StringProcessorStruct) Process(input *C.zend_string, mode int64) unsafe.Pointer {
	str := frankenphp.GoString(unsafe.Pointer(input))

	switch mode {
	case MODE_LOWERCASE:
		str = strings.ToLower(str)
	case MODE_UPPERCASE:
		str = strings.ToUpper(str)
	}

	return frankenphp.PHPString(str, false)
}
```

### 使用命名空間

產生器支援使用 `//export_php:namespace` 指令將 PHP 擴充功能的函式、類別和常數組織在命名空間下。這有助於避免命名衝突，並為擴充功能的 API 提供更好的組織。

#### 宣告命名空間

在 Go 檔案的頂部使用 `//export_php:namespace` 指令將所有匯出的符號置於特定命名空間下：

```go
//export_php:namespace My\Extension
package example

import (
    "unsafe"

    "github.com/dunglas/frankenphp"
)

//export_php:function hello(): string
func hello() string {
    return "Hello from My\\Extension namespace!"
}

//export_php:class User
type UserStruct struct {
    // 內部欄位
}

//export_php:method User::getName(): string
func (u *UserStruct) GetName() unsafe.Pointer {
    return frankenphp.PHPString("John Doe", false)
}

//export_php:const
const STATUS_ACTIVE = 1
```

#### 在 PHP 中使用命名空間擴充功能

宣告命名空間後，所有函式、類別和常數都置於 PHP 中的該命名空間下：

```php
<?php

echo My\Extension\hello(); // "Hello from My\Extension namespace!"

$user = new My\Extension\User();
echo $user->getName(); // "John Doe"

echo My\Extension\STATUS_ACTIVE; // 1
```

#### 重要說明

- 每個檔案只允許**一個**命名空間指令。如果找到多個命名空間指令，產生器將返回錯誤。
- 命名空間適用於檔案中的**所有**匯出符號：函式、類別、方法和常數。
- 命名空間名稱遵循 PHP 命名空間約定，使用反斜線（`\`）作為分隔符。
- 如果未宣告命名空間，符號將照常匯出到全域命名空間。

### 產生擴充功能

這就是神奇之處，現在可以產生您的擴充功能了。您可以使用以下指令執行產生器：

```console
GEN_STUB_SCRIPT=php-src/build/gen_stub.php frankenphp extension-init my_extension.go
```

> [!NOTE]
> 不要忘記將 `GEN_STUB_SCRIPT` 環境變數設定為您之前下載的 PHP 原始碼中 `gen_stub.php` 檔案的路徑。這是手動實作部分中提到的相同 `gen_stub.php` 腳本。

如果一切順利，應該建立了一個名為 `build` 的新目錄。此目錄包含擴充功能的產生檔案，包括帶有產生的 PHP 函式存根的 `my_extension.go` 檔案。

### 將產生的擴充功能整合到 FrankenPHP

我們的擴充功能現在已準備好編譯並整合到 FrankenPHP 中。要執行此操作，請參考 FrankenPHP [編譯文件](compile.md)以了解如何編譯 FrankenPHP。使用 `--with` 旗標新增模組，指向您的模組路徑：

```console
CGO_ENABLED=1 \
XCADDY_GO_BUILD_FLAGS="-ldflags='-w -s' -tags=nobadger,nomysql,nopgx" \
CGO_CFLAGS=$(php-config --includes) \
CGO_LDFLAGS="$(php-config --ldflags) $(php-config --libs)" \
xcaddy build \
    --output frankenphp \
    --with github.com/my-account/my-module/build
```

請注意，您指向在產生步驟期間建立的 `/build` 子目錄。但是，這不是強制性的：您也可以將產生的檔案複製到您的模組目錄並直接指向它。

### 測試您產生的擴充功能

您可以建立一個 PHP 檔案來測試您建立的函式和類別。例如，建立一個包含以下內容的 `index.php` 檔案：

```php
<?php

// 使用全域常數
var_dump(repeat_this('Hello World', 5, STR_REVERSE));

// 使用類別常數
$processor = new StringProcessor();
echo $processor->process('Hello World', StringProcessor::MODE_LOWERCASE);  // "hello world"
echo $processor->process('Hello World', StringProcessor::MODE_UPPERCASE);  // "HELLO WORLD"
```

一旦您將擴充功能整合到 FrankenPHP 中（如上一節所示），您可以使用 `./frankenphp php-server` 執行此測試檔案，您應該會看到您的擴充功能正常工作。

## 手動實作

如果您想了解擴充功能的工作原理或需要完全控制擴充功能，您可以手動編寫它們。這種方法為您提供完全控制，但需要更多樣板程式碼。

### 基本函式

我們將看到如何在 Go 中編寫一個簡單的 PHP 擴充功能，該擴充功能定義了一個新的原生函式。此函式將從 PHP 呼叫，並將觸發一個在 Caddy 日誌中記錄訊息的 goroutine。此函式不接受任何參數，也不返回任何內容。

#### 定義 Go 函式

在您的模組中，您需要定義一個將從 PHP 呼叫的新原生函式。要執行此操作，請建立一個具有您想要的名稱的檔案，例如 `extension.go`，並新增以下程式碼：

```go
package example

// #include "extension.h"
import "C"
import (
	"log/slog"
	"unsafe"

	"github.com/dunglas/frankenphp"
)

func init() {
	frankenphp.RegisterExtension(unsafe.Pointer(&C.ext_module_entry))
}

//export go_print_something
func go_print_something() {
	go func() {
		slog.Info("Hello from a goroutine!")
	}()
}
```

`frankenphp.RegisterExtension()` 函式透過處理內部 PHP 註冊邏輯來簡化擴充功能註冊程序。`go_print_something` 函式使用 `//export` 指令表示它將在我們將編寫的 C 程式碼中可存取，這要歸功於 CGO。

在此範例中，我們的新函式將觸發一個在 Caddy 日誌中記錄訊息的 goroutine。

#### 定義 PHP 函式

要允許 PHP 呼叫我們的函式，我們需要定義相應的 PHP 函式。為此，我們將建立一個存根檔案，例如 `extension.stub.php`，其中包含以下程式碼：

```php
<?php

/** @generate-class-entries */

function go_print(): void {}
```

此檔案定義了 `go_print()` 函式的簽章，該函式將從 PHP 呼叫。`@generate-class-entries` 指令允許 PHP 自動為我們的擴充功能產生函式條目。

這不是手動完成的，而是使用 PHP 原始碼中提供的腳本（請務必根據您的 PHP 原始碼所在的位置調整 `gen_stub.php` 腳本的路徑）：

```bash
php ../php-src/build/gen_stub.php extension.stub.php
```

此腳本將產生一個名為 `extension_arginfo.h` 的檔案，其中包含 PHP 知道如何定義和呼叫我們的函式所需的資訊。

#### 編寫 Go 和 C 之間的橋接

現在，我們需要編寫 Go 和 C 之間的橋接。在您的模組目錄中建立一個名為 `extension.h` 的檔案，內容如下：

```c
#ifndef _EXTENSION_H
#define _EXTENSION_H

#include <php.h>

extern zend_module_entry ext_module_entry;

#endif
```

接下來，建立一個名為 `extension.c` 的檔案，該檔案將執行以下步驟：

- 包含 PHP 標頭；
- 宣告我們的新原生 PHP 函式 `go_print()`；
- 宣告擴充功能中繼資料。

讓我們從包含所需的標頭開始：

```c
#include <php.h>
#include "extension.h"
#include "extension_arginfo.h"

// 包含 Go 匯出的符號
#include "_cgo_export.h"
```

然後我們將 PHP 函式定義為原生語言函式：

```c
PHP_FUNCTION(go_print)
{
    ZEND_PARSE_PARAMETERS_NONE();

    go_print_something();
}

zend_module_entry ext_module_entry = {
    STANDARD_MODULE_HEADER,
    "ext_go",
    ext_functions, /* Functions */
    NULL,          /* MINIT */
    NULL,          /* MSHUTDOWN */
    NULL,          /* RINIT */
    NULL,          /* RSHUTDOWN */
    NULL,          /* MINFO */
    "0.1.1",
    STANDARD_MODULE_PROPERTIES
};
```

在這種情況下，我們的函式不接受任何參數，也不返回任何內容。它只是呼叫我們之前定義的 Go 函式，該函式使用 `//export` 指令匯出。

最後，我們在 `zend_module_entry` 結構中定義擴充功能的中繼資料，例如其名稱、版本和屬性。此資訊對於 PHP 識別和載入我們的擴充功能是必需的。請注意，`ext_functions` 是我們定義的 PHP 函式的指標陣列，它由 `gen_stub.php` 腳本在 `extension_arginfo.h` 檔案中自動產生。

擴充功能註冊由我們在 Go 程式碼中呼叫的 FrankenPHP 的 `RegisterExtension()` 函式自動處理。

### 進階用法

現在我們知道如何在 Go 中建立基本的 PHP 擴充功能，讓我們使我們的範例複雜化。我們現在將建立一個 PHP 函式，該函式接受字串作為參數並返回其大寫版本。

#### 定義 PHP 函式存根

要定義新的 PHP 函式，我們將修改我們的 `extension.stub.php` 檔案以包含新的函式簽章：

```php
<?php

/** @generate-class-entries */

/**
 * Converts a string to uppercase.
 *
 * @param string $string The string to convert.
 * @return string The uppercase version of the string.
 */
function go_upper(string $string): string {}
```

> [!TIP]
> 不要忽視函式的文件！您可能會與其他開發人員分享您的擴充功能存根，以記錄如何使用您的擴充功能以及哪些功能可用。

透過使用 `gen_stub.php` 腳本重新產生存根檔案，`extension_arginfo.h` 檔案應如下所示：

```c
ZEND_BEGIN_ARG_WITH_RETURN_TYPE_INFO_EX(arginfo_go_upper, 0, 1, IS_STRING, 0)
    ZEND_ARG_TYPE_INFO(0, string, IS_STRING, 0)
ZEND_END_ARG_INFO()

ZEND_FUNCTION(go_upper);

static const zend_function_entry ext_functions[] = {
    ZEND_FE(go_upper, arginfo_go_upper)
    ZEND_FE_END
};
```

我們可以看到 `go_upper` 函式是用 `string` 類型的參數和 `string` 的返回類型定義的。

#### Go 和 PHP/C 之間的類型轉換

您的 Go 函式無法直接接受 PHP 字串作為參數。您需要將其轉換為 Go 字串。幸運的是，FrankenPHP 提供了輔助函式來處理 PHP 字串和 Go 字串之間的轉換，類似於我們在產生器方法中看到的內容。

標頭檔案保持簡單：

```c
#ifndef _EXTENSION_H
#define _EXTENSION_H

#include <php.h>

extern zend_module_entry ext_module_entry;

#endif
```

我們現在可以在我們的 `extension.c` 檔案中編寫 Go 和 C 之間的橋接。我們將直接將 PHP 字串傳遞給我們的 Go 函式：

```c
PHP_FUNCTION(go_upper)
{
    zend_string *str;

    ZEND_PARSE_PARAMETERS_START(1, 1)
        Z_PARAM_STR(str)
    ZEND_PARSE_PARAMETERS_END();

    zend_string *result = go_upper(str);
    RETVAL_STR(result);
}
```

您可以在 [PHP Internals Book](https://www.phpinternalsbook.com/php7/extensions_design/php_functions.html#parsing-parameters-zend-parse-parameters) 的專用頁面中了解更多關於 `ZEND_PARSE_PARAMETERS_START` 和參數解析的資訊。在這裡，我們告訴 PHP 我們的函式接受一個 `string` 類型的必需參數作為 `zend_string`。然後，我們將此字串直接傳遞給我們的 Go 函式，並使用 `RETVAL_STR` 返回結果。

只剩下一件事要做：在 Go 中實作 `go_upper` 函式。

#### 實作 Go 函式

我們的 Go 函式將接受 `*C.zend_string` 作為參數，使用 FrankenPHP 的輔助函式將其轉換為 Go 字串，處理它，並將結果作為新的 `*C.zend_string` 返回。輔助函式為我們處理所有記憶體管理和轉換複雜性。

```go
package example

// #include <Zend/zend_types.h>
import "C"
import (
    "unsafe"
    "strings"

    "github.com/dunglas/frankenphp"
)

//export go_upper
func go_upper(s *C.zend_string) *C.zend_string {
    str := frankenphp.GoString(unsafe.Pointer(s))

    upper := strings.ToUpper(str)

    return (*C.zend_string)(frankenphp.PHPString(upper, false))
}
```

這種方法比手動記憶體管理更乾淨和安全。
FrankenPHP 的輔助函式自動處理 PHP 的 `zend_string` 格式和 Go 字串之間的轉換。
`PHPString()` 中的 `false` 參數表示我們想要建立一個新的非持久字串（在請求結束時釋放）。

> [!TIP]
>
> 在此範例中，我們不執行任何錯誤處理，但您應該始終檢查指標不是 `nil`，並且資料在 Go 函式中使用之前是有效的。

### 將擴充功能整合到 FrankenPHP

我們的擴充功能現在已準備好編譯並整合到 FrankenPHP 中。要執行此操作，請參考 FrankenPHP [編譯文件](compile.md)以了解如何編譯 FrankenPHP。使用 `--with` 旗標新增模組，指向您的模組路徑：

```console
CGO_ENABLED=1 \
XCADDY_GO_BUILD_FLAGS="-ldflags='-w -s' -tags=nobadger,nomysql,nopgx" \
CGO_CFLAGS=$(php-config --includes) \
CGO_LDFLAGS="$(php-config --ldflags) $(php-config --libs)" \
xcaddy build \
    --output frankenphp \
    --with github.com/my-account/my-module
```

就是這樣！您的擴充功能現在已整合到 FrankenPHP 中，可以在您的 PHP 程式碼中使用。

### 測試您的擴充功能

將擴充功能整合到 FrankenPHP 後，您可以建立一個 `index.php` 檔案，其中包含您實作的函式的範例：

```php
<?php

// 測試基本函式
go_print();

// 測試進階函式
echo go_upper("hello world") . "\n";
```

您現在可以使用 `./frankenphp php-server` 使用此檔案執行 FrankenPHP，您應該會看到您的擴充功能正常工作。
