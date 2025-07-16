# @kunoichi/grab-deps

WordPress開発におけるjs/cssファイルから依存関係情報を抽出するためのツールセットです。

[日本語（Japanese）](https://github.com/kuno1/grab-deps/wiki/README-ja)も利用可能です。

[![TEST](https://github.com/kuno1/grab-deps/actions/workflows/npm.yml/badge.svg)](https://github.com/kuno1/grab-deps/actions/workflows/npm.yml)

このライブラリは、js/cssに関する依存関係とパス情報を含む`wp-dependencies.json`を出力します。

- phpファイルから依存関係を指定する必要はありません。
- アセットの登録とキューへの追加を自動化できます。

## インストール

```bash
npm install @kunoichi/grab-deps
```

## 使用法

テーマ/プラグインのディレクトリ構造が以下のようになっていると仮定します。

```bash
assets
- js
  - main.js
- css
  - style.css
```

以下のタスクを[ npm スクリプト](https://docs.npmjs.com/misc/scripts)または[ gulpfile.js ](https://gulpjs.com/)に定義します。

### NPM スクリプト

バージョン2.0.0以降、CLIインターフェースが利用可能です。
[@wordpress/scripts](https://www.npmjs.com/package/@wordpress/scripts)でJavaScriptをトランスパイルする必要がある場合は、依存関係を追加してください。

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

`grab-deps-image 'test/src/images/**/*.{jpg,png,gif,svg}' test/dist/images`も利用可能です。詳細についてはピア依存関係を参照してください。

### Gulp

```js
// gulpfile.js
const gulp = require( 'gulp' );
const { dumpSetting } = require('@kunoichi/grab-deps');

// Dumpタスク。
gulp.task( 'dump', function( done ) {
  dumpSetting( 'assets' );
  done();
} );

// assetsディレクトリを監視。
gulp.task( 'watch', function () {
  // assetsの変更を監視し、ダンプを実行。
  gulp.watch( [ 'assets/**/*.css', 'assets/**/*.js' ], gulp.task( 'dump' ) );
} );
```

これで、アセットディレクトリに加えた変更に応じて、更新されたダンプ情報を取得できます。

## WordPressでのアセット登録

あなたのテーマフォルダに`assets/js/app.js`があると仮定します。
ライセンスコメントにパラメータを追加します。

```js
/*!
 * My Plugin main JS
 * 
 * @handle my-plugin-app
 * @version 2.1.0
 * @footer false
 * @deps jquery, jquery-masonry, wp-i18n
 */
console.log( 'このスクリプトはjQuery Masonryを実行します。' );
```

ライセンスコメントに@paramsを追加した後、先に設定したスクリプトを実行します。
```
npm run dump
```
すると、次のような設定ファイル`wp-dependencies.json`が得られます。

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
// このコードはテーマのfunctions.phpにあります
add_action( 'init', function() {
    // 設定を配列としてロードします。
    $settings = json_decode( file_get_contents( __DIR__ . '/wp-dependencies.json' ), true );
    // 各設定を登録します。
    foreach ( $settings as $setting ) {
        $handle  = $setting['handle'];
        $version = $setting['hash']; // @versionを指定することもできます。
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
            // 例えば、スクリプトの翻訳を設定します。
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

これで、`wp_enqueue_script( 'my-app-js' )`や`wp_enqueue_style( 'my-blocks-alert-css' )`で任意のスクリプト/スタイルをエンキューできます。

## ESモジュールサポート (v3.0.0+)

バージョン3.0.0以降、grab-depsはESモジュール形式をサポートしており、自動グローバル登録コード生成が可能です。この機能により、WordPressとの互換性を維持しながら、最新のJavaScriptモジュールを記述できます。

### 利点

- **より良い開発体験**: 標準ESモジュール構文を書きます。
- **テストフレンドリー**: Jestや他のテストフレームワークとのモックとテストが容易です。
- **IDEサポート**: 完全なオートコンプリート、型チェック、リファクタリングサポートがあります。
- **シングルコードベース**: 開発/テスト（ESモジュール）と本番（グローバル変数）で同じコードを使用します。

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

| オプション | 必要 | 説明 |
|------------|------|------|
| `namespace` | はい | ライブラリの名前空間プレフィックス（例: `@mylib/utils/date`の場合は"mylib"） |
| `srcDir` | いいえ | ソースディレクトリ（デフォルト: "src"） |
| `autoHandleGeneration` | いいえ | フォルダー構造に基づいてハンドル名を自動生成 |
| `autoImportDetection` | いいえ | 名前空間インポートを自動検出し依存関係として追加 |
| `globalExportGeneration` | いいえ | ESモジュール用のグローバル登録コードを生成 |

### ESモジュールの記述

標準のESモジュール形式でJavaScriptを記述します。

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

設定した名前空間を使用してモジュールをインポートします。

```javascript
// src/app.js
/*!
 * メインアプリケーション
 * @version 1.0.0
 */

import { formatDate, parseDate } from '@mylib/utils/date';
import { helper } from './helper.js';  // 相対インポートは通常通り機能します。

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

### 生成される出力

`grab-deps dump`を実行すると、ツールは次のことを行います。

1. フォルダー構造に基づいてハンドル名を自動生成します：
   - `src/utils/date.js` → `mylib-utils-date`
   - `src/app.js` → `mylib-app`

2. 名前空間インポートから依存関係を自動検出します：
   - `@mylib/utils/date` → `mylib-utils-date`依存関係

3. ブラウザ互換性のためのグローバル登録コードを生成します：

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

### JSON出力例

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
    "globalRegistration": "// グローバル登録コードはこちら..."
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
    "globalRegistration": "// グローバル登録コードはこちら..."
  }
]
```

### WordPress統合

生成されたグローバル登録コードは、WordPressテーマ/プラグインに含めてESモジュールをグローバル変数として利用できます。

```php
// テーマ/プラグイン内
add_action('wp_enqueue_scripts', function() {
    $settings = json_decode(file_get_contents(__DIR__ . '/wp-dependencies.json'), true);
    
    foreach ($settings as $setting) {
        // 通常通りスクリプトを登録します。
        wp_register_script(
            $setting['handle'],
            get_template_directory_uri() . '/' . $setting['path'],
            $setting['deps'],
            $setting['version'],
            ['in_footer' => $setting['footer']]
        );
        
        // 利用可能な場合はグローバル登録コードを追加。
        if (!empty($setting['globalRegistration'])) {
            wp_add_inline_script($setting['handle'], $setting['globalRegistration'], 'after');
        }
    }
});
```

### 開発ワークフロー

1. **ESモジュールの記述**: 標準の`export`/`import`構文を使用します。
2. **テストの実行**: ESモジュールに直接Jestや他のテストフレームワークを使用します。
3. **本番用のビルド**: `grab-deps`はWordPress互換のグローバル変数を生成します。
4. **デプロイ**: WordPressはグローバル登録コードを持つスクリプトを読み込みます。

このアプローチにより、最新の開発体験とWordPress互換性を両立させることができます。

## 高度な機能

### @wordpress/scripts統合によるJavaScriptコンパイル

`grab-deps js`コマンドは、webpack.config.jsを活用した高度なJavaScriptコンパイル機能を提供し、@wordpress/scriptsの機能をオーバーライドします。

**主な機能:**
- **ES6エクスポート問題の解決**: ES6専用のエクスポートから生成された空のコンパイルファイルを自動的に処理します。
- **グローバル登録コード生成**: ESモジュールをグローバルにアクセス可能な変数に変換します。
- **依存関係の自動検出**: asset.phpファイルから依存関係を抽出します。
- **階層ディレクトリ処理**: ソースディレクトリ構造を維持します。

コンパイルプロセスに関する詳細な技術情報については、以下をご覧ください:
📖 **[アーキテクチャ文書](docs/grab-deps-js-architecture.md)**

## サポートされているヘッダー情報

| 名前      | デフォルト                            | 型      | ターゲット | 可能な値       |
|-----------|--------------------------------------|---------|------------|-----------------|
| @version  | 0.0.0                                | 文字列  | 両方       | 1.0.0           |
| @handle   | 拡張子なしの基本ファイル名          | 文字列  | 両方       | my-script       |
| @deps     | 空                                   | 配列    | 両方       | [jquery, my-js] |
| @footer   | true                                 | ブール  | js         | trueまたはfalse |
| @strategy | 空                                   | 文字列  | css        | defer,async     |
| @media    | all                                  | 文字列  | css        | screen, print   |
| @cssmedia | `@media`と同じ。メディアクエリを避ける。 | 文字列  | css        | screen, print   |

> [!TIP]
> 1. すべてのファイルには`hash`プロパティがあります。これはファイルコンテンツのmd5ハッシュであり、`wp_register_(script|style)`の`version`引数に便利です。
> 2. CSSがメディアクエリを含み、grab-depsが誤って解析した場合、`@cssmedia`を使用してそれを回避できます。

### JSON例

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

現在、webpackなどの一部のコンパイラー/トランスパイラーはライセンスコメントを抽出します。元のファイルが以下のような場合：

```js
/*!
 * メインアプリファイル.js
 *
 * @version 2.0.0
 */
console.log( 'レンダリングを開始します！' );
```

`file.js`は以下のようにコンパイルされます。

```js
console.log('レンダリングを開始します！');
```

同じディレクトリに、`file.js.LICENSE.txt`がエクスポートされます。

```js
/*!
 * メインアプリファイル.js
 *
 * @version 2.0.0
 */
```

そのため、`@kunoichi/grab-deps`はデフォルトで.LICENSE.txt形式をサポートします。`dumpSetting`の第3引数`suffix`は他の形式もサポートします。

```js
// JSライセンスが`app.js.txt`にある場合、
// サフィックスを設定できます。
dumpSetting( 'assets', './wp-dependencies.json', '.txt' );
// ライセンスが他の形式の場合は、関数を指定します。
dumpSetting( 'assets', './wp-dependencies.json', function( path ) {
  // パスをライセンス.txtに変換します。
  return licensePath;
} );
```

---

<p style="text-align: center;">
&copy; 2019 <a href="https://tarosky.co.jp">TAROSKY</a>
</p>