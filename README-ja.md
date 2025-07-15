# @kunoichi/grab-deps

WordPress開発におけるjs/cssファイルから依存関係情報を抽出するためのツールセットです。

[日本語（Japanese）](https://github.com/kuno1/grab-deps/wiki/README-ja)も利用可能です。

[![TEST](https://github.com/kuno1/grab-deps/actions/workflows/npm.yml/badge.svg)](https://github.com/kuno1/grab-deps/actions/workflows/npm.yml)

このライブラリは、js/cssに関する依存関係とパス情報を含む`wp-dependencies.json`をダンプします。

- phpファイルから依存関係を指定する必要はありません。
- アセットの登録とエンキューを自動化できます。

## インストール

```bash
npm install @kunoichi/grab-deps
```

## 使い方

テーマやプラグインのディレクトリ構造が以下のようになっていると仮定しましょう。

```bash
assets
- js
  - main.js
- css
  - style.css
```

以下のタスクを[package.jsonのnpmスクリプト](https://docs.npmjs.com/misc/scripts)または[gulpfile.js](https://gulpjs.com/)に定義します。

### NPMスクリプト

バージョン2.0.0以降、CLIインターフェースが利用可能です。
[@wordpress/scripts](https://www.npmjs.com/package/@wordpress/scripts)を使ってJavaScriptをトランスパイルする必要がある場合は、依存関係を追加してください。

```json
{
	"dependencies": {
		"@kunoichi/grab-deps": "^2.0.0",
		"@wordpress/scripts": "^27.0.0"
	},
	"scripts": {
		"dump": "grab-deps dump assets",
		"transpile": "grab-deps js src/js assets/js"
  }
}
```

`grab-deps-image 'test/src/images/**/*.{jpg,png,gif,svg}' test/dist/images`も利用可能です。詳細はピア依存関係を参照してください。

### Gulp

```js
// gulpfile.js
const gulp = require( 'gulp' );
const { dumpSetting } = require('@kunoichi/grab-deps');

// ダンプタスク。
gulp.task( 'dump', function( done ) {
  dumpSetting( 'assets' );
  done();
} );

// アセットディレクトリを監視。
gulp.task( 'watch', function () {
  // アセットの変更を監視し、ダンプする。
  gulp.watch( [ 'assets/**/*.css', 'assets/**/*.js' ], gulp.task( 'dump' ) );
} );
```

これで、アセットディレクトリの変更にかかわらず、最新のダンプ情報を取得できます。

## WordPressでのアセット登録

テーマフォルダーに`assets/js/app.js`があると仮定します。
ライセンスコメントに@paramsを追加します。

```js
/*!
 * My Plugin main JS
 * 
 * @handle my-plugin-app
 * @version 2.1.0
 * @footer false
 * @deps jquery, jquery-masonry, wp-i18n
 */
console.log( 'This script runs jQuery Masonry.' );
```

ライセンスコメントに@paramsを追加した後、以前に設定したスクリプトを実行します。
```
npm run dump
```
そして、以下のような設定ファイル`wp-dependencies.json`を取得できます。

```json
[
  {
    "handle": "my-plugin",
    "version": "2.1.0",
    "path": "assets/js/app.js",
    "hash": "5e84fd5b5817a6397aeef4240afeb97a",
    "deps": [ "jquery", "jquery-masonry", "wp-i18n" ],
    "ext": "js",
    "footer": true,
    "media": "all"
  }
]
```

これで、PHPを通じてアセットを一括登録できます。

```php
// このコードはテーマのfunctions.php内にあります。
add_action( 'init', function() {
    // 配列として設定を読み込み。
    $settings = json_decode( file_get_contents( __DIR__ . '/wp-dependencies.json' ), true );
    // 各設定を登録。
    foreach ( $settings as $setting ) {
        $handle  = $setting['handle'];
        $version = $setting['hash']; // @versionを指定することもできます
        $url     = get_template_directory_uri() . '/' . $setting['path'];
        if ( 'js' === $setting['ext'] ) {
            // JavaScriptを登録。
            $script_setting = [
            	'in_footer' => $setting['footer'],
            ];
            if ( in_array( $setting['strategy'], [ 'async', 'defer' ], true ) ) {
            	$script_setting['strategy'] = $setting['strategy'];
            }
            wp_register_script( $handle, $url, $setting['deps'], $version, $script_setting );
            // ここで追加の設定を行うことができます。
            // 例えば、スクリプトの翻訳を設定。
            if ( in_array( 'wp-i18n', $setting['deps'], true ) ) {
                wp_set_script_translation();
            }
        } else {
            // これはCSSです。
            wp_register_style( $handle, $url, $setting['deps'], $version, $setting['media'] ); 
        }
    }
} );
```

これで、`wp_enqueue_script( 'my-app-js' )`や`wp_enqueue_style( 'my-blocks-alert-css' )`でスクリプトやスタイルをエンキューできます。

## ESモジュールサポート (v3.0.0+)

バージョン3.0.0から、grab-depsはESモジュール形式の自動グローバル登録コード生成をサポートします。この機能により、WordPressとの互換性を保ちながら、モダンなJavaScriptモジュールを書くことができます。

### 利点

- **より良い開発体験**: 標準ESモジュール構文を使用
- **テストしやすい**: Jestやその他のテストフレームワークで簡単なモックやテストが可能
- **IDEサポート**: 完全なオートコンプリート、型チェック、リファクタリングサポート
- **単一のコードベース**: 開発/テスト（ESモジュール）と本番（グローバル変数）に同じコードを使用

### 設定

`package.json`に設定を追加します。

```json
{
  "grabDeps": {
    "namespace": "mylib",
    "srcDir": "src",
    "autoHandleGeneration": true,
    "autoImportDetection": true,
    "globalExportGeneration": true
  }
}
```

#### 設定オプション

| オプション | 必須 | 説明 |
|------------|------|------|
| `namespace` | はい | ライブラリの名前空間プレフィックス（例: `@mylib/utils/date`なら"mylib"） |
| `srcDir` | いいえ | ソースディレクトリ（デフォルト: "src"） |
| `autoHandleGeneration` | いいえ | フォルダ構造に基づいてハンドル名を自動生成 |
| `autoImportDetection` | いいえ | 名前空間インポートを自動検出し、依存関係として追加 |
| `globalExportGeneration` | いいえ | ESモジュール用のグローバル登録コードを生成 |

### ESモジュールの作成

標準のESモジュール形式でJavaScriptを書きます。

```javascript
// src/utils/date.js
/*!
 * 日付ユーティリティ関数
 * @version 1.0.0
 */

export const formatDate = (date) => {
    return date.toISOString().split('T')[0];
};

export const parseDate = (dateString) => {
    return new Date(dateString);
};

export const addDays = (date, days) => {
    const result = new Date(date);
    result.setDate(result.getDate() + days);
    return result;
};

export default {
    formatDate,
    parseDate,
    addDays
};
```

### 名前空間インポートの使用

設定した名前空間を使ってモジュールをインポートします：

```javascript
// src/app.js
/*!
 * メインアプリケーション
 * @version 1.0.0
 */

import { formatDate, parseDate } from '@mylib/utils/date';
import { helper } from './helper.js';  // 相対インポートは通常通り動作します

export const initApp = () => {
    const today = new Date();
    console.log('今日:', formatDate(today));
    
    const parsed = parseDate('2023-01-15');
    console.log('解析結果:', parsed);
};

export const getAppVersion = () => {
    return '1.0.0';
};
```

### 生成された出力

`grab-deps dump`を実行すると、ツールは：

1. **フォルダ構造に基づいてハンドル名を自動生成**します：
   - `src/utils/date.js` → `mylib-utils-date`
   - `src/app.js` → `mylib-app`

2. **名前空間インポートから依存関係を自動検出**します：
   - `@mylib/utils/date` → `mylib-utils-date` 依存関係

3. **ブラウザ互換性のためのグローバル登録コードを生成**します。

```javascript
// 自動生成されたグローバル登録コード
window.mylib = window.mylib || {};
window.mylib.utils = window.mylib.utils || {};
window.mylib.utils.date = Object.assign(window.mylib.utils.date || {}, {
    formatDate: formatDate,
    parseDate: parseDate,
    addDays: addDays
});
window.mylib.utils.date.default = window.mylib.utils.date.default || {};
```

### JSON出力の例

```json
[
  {
    "handle": "mylib-utils-date",
    "path": "src/utils/date.js",
    "ext": "js",
    "version": "1.0.0",
    "deps": [],
    "footer": true,
    "media": "all",
    "strategy": "",
    "hash": "abc123...",
    "globalRegistration": "// グローバル登録コードここに..."
  },
  {
    "handle": "mylib-app",
    "path": "src/app.js",
    "ext": "js",
    "version": "1.0.0",
    "deps": ["mylib-utils-date"],
    "footer": true,
    "media": "all",
    "strategy": "",
    "hash": "def456...",
    "globalRegistration": "// グローバル登録コードここに..."
  }
]
```

### WordPressとの統合

生成されたグローバル登録コードをWordPressテーマ/プラグインに含めてESモジュールをグローバル変数として利用できます。

```php
// テーマ/プラグイン内
add_action('wp_enqueue_scripts', function() {
    $settings = json_decode(file_get_contents(__DIR__ . '/wp-dependencies.json'), true);
    
    foreach ($settings as $setting) {
        // スクリプトを通常通り登録
        wp_register_script(
            $setting['handle'],
            get_template_directory_uri() . '/' . $setting['path'],
            $setting['deps'],
            $setting['version'],
            ['in_footer' => $setting['footer']]
        );
        
        // 利用可能であればグローバル登録コードを追加
        if (!empty($setting['globalRegistration'])) {
            wp_add_inline_script($setting['handle'], $setting['globalRegistration'], 'after');
        }
    }
});
```

### 開発ワークフロー

1. **ESモジュールを書く**: 標準の`export`/`import`構文を使用
2. **テストを実行**: ESモジュールに対して直接Jestや他のテストフレームワークを使用
3. **本番用にビルド**: `grab-deps`がWordPress互換のグローバル変数を生成
4. **デプロイ**: WordPressがグローバル登録コードでスクリプトを読み込む

このアプローチにより、モダンな開発体験とWordPressとの互換性を両立させることができます。

## サポートされているヘッダー情報

| 名前       | デフォルト                          | タイプ   | 対象    | 可能な値             |
|------------|-------------------------------------|----------|---------|----------------------|
| @version   | 0.0.0                              | 文字列   | 両方    | 1.0.0                |
| @handle    | 拡張子を除くファイル名              | 文字列   | 両方    | my-script            |
| @deps      | 空                                  | 配列     | 両方    | [jquery, my-js]      |
| @footer    | 真                                  | ブール値 | js      | trueまたはfalse     |
| @strategy  | 空                                  | 文字列   | css     | defer, async         |
| @media     | all                                 | 文字列   | css     | screen, print        |
| @cssmedia  | `@media`と同じ。メディアクエリを避ける。 | 文字列   | css     | screen, print        |

> [!TIP]
> 1. すべてのファイルには`hash`プロパティがあります。これはファイル内容のmd5ハッシュで、`wp_register_(script|style)`の`version`引数に便利です。
> 2. CSSにメディアクエリが含まれていて、grab-depsが不本意に解析した場合、`@cssmedia`を使用して回避できます。

### JSONの例

```json
[
	{
		"path": "assets/js/app.js",
		"version": "0.0.0",
		"deps": [
			"jquery",
			"wp-api-fetch"
		],
		"hash": "900150983cd24fb0d6963f7d28e17f72",
		"strategy": "defer",
		"footer": true,
		"handle": "my-app"
	},
	{
		"path": "assets/css/style.css",
		"version": "0.0.0",
		"deps": [ "bootstrap" ],
		"hash": "900150983cd24fb0d6963f7d28e17f72",
		"media": "screen",
		"handle": "my-style"
	}
]
```

### ライセンステキスト

現在、[webpack](https://webpack.js.org/plugins/terser-webpack-plugin/)のようなコンパイラ/トランスパイラは、ライセンスコメントを抽出します。元のファイルが以下のような場合：

```js
/*!
 * Main app file.js
 *
 * @version 2.0.0
 */
console.log( 'Start rendering!' );
```

`file.js`は以下のようにコンパイルされます：

```js
console.log('Start rendering!');
```

同じディレクトリに、`file.js.LICENSE.txt`がエクスポートされます。

```js
/*!
 * Main app file.js
 *
 * @version 2.0.0
 */
```

この場合、`@kunoichi/grab-deps`はデフォルトで`.LICENSE.txt`形式をサポートします。`dumpSetting`の3番目の引数`suffix`は他の形式をサポートします。

```js
// JSライセンスが`app.js.txt`にある場合、
// サフィックスを設定できます。
dumpSetting( 'assets', './wp-dependencies.json', '.txt' );
// ライセンスが他の形式の場合、関数を指定します。
dumpSetting( 'assets', './wp-dependencies.json', function( path ) {
  // パスをあなたのlicense.txtに変換する。
  return licensePath;
} );
```

---

<p style="text-align: center;">
&copy; 2019 <a href="https://tarosky.co.jp">TAROSKY</a>
</p>