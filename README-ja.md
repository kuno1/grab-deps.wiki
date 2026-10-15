# @kunoichi/grab-deps

WordPress開発において、js/cssファイルから依存関係の情報を抽出するためのツールセットです。

[日本語（Japanese）](https://github.com/kuno1/grab-deps/wiki/README-ja)版もあります。

このライブラリは、js/cssの依存関係とパス情報を含む `wp-dependencies.json` を出力します。

- phpファイルで依存関係を指定する必要がなくなります。
- アセットの登録と読み込みを自動化できます。

## インストール

```bash
npm install @kunoichi/grab-deps
```

## 使い方

テーマ／プラグインのディレクトリ構成が以下のようになっているとします。

```bash
assets
- js
  - main.js
- css
  - style.css
```

[npm scripts](https://docs.npmjs.com/misc/scripts) または [gulpfile.js](https://gulpjs.com/) に以下のタスクを定義します。

### NPM Scripts

バージョン2.0.0以降、CLIインターフェースが利用可能です。
`@wordpress/scripts` は（v3.3.0以降）**オプション**のpeer dependencyであり、自動ではインストールされません。`grab-deps dump` はこれがなくても動作します。`grab-deps js` でJavaScriptをトランスパイルする必要がある場合は、[@wordpress/scripts](https://www.npmjs.com/package/@wordpress/scripts) を依存関係に追加してください。

```json
{
	"devDependencies": {
		"@kunoichi/grab-deps": "^3.3.0",
		"@wordpress/scripts": "^36.0.0"
	},
	"scripts": {
		"dump": "grab-deps dump assets",
		"transpile": "grab-deps js src/js assets/js"
  }
}
```

`grab-deps-image 'test/src/images/**/*.{jpg,png,gif,svg}' test/dist/images` も利用可能です。

画像最適化機能はimageminパッケージに依存しています。これらは（v3.3.0以降）**オプション**のpeer dependencyであり、自動ではインストールされません。`grab-deps-image` を使う場合のみインストールしてください。

```bash
npm install --save-dev imagemin imagemin-gifsicle imagemin-jpegtran imagemin-pngquant imagemin-svgo
```

### Gulp

```js
// gulpfile.js
const gulp = require( 'gulp' );
const { dumpSetting } = require('@kunoichi/grab-deps');

// Dump task.
gulp.task( 'dump', function( done ) {
  dumpSetting( 'assets' );
  done();
} );

// Watch assets directory.
gulp.task( 'watch', function () {
  // Watch assets change and dump.
  gulp.watch( [ 'assets/**/*.css', 'assets/**/*.js' ], gulp.task( 'dump' ) );
} );
```

これで、assetsディレクトリにどのような変更を加えても、最新のダンプ情報を取得できます。

## WordPressでアセットを登録する

テーマフォルダに `assets/js/app.js` があるとします。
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

ライセンスコメントに@paramsを追加したら、先ほど設定したスクリプトを実行します。
```
npm run dump
```
すると、以下のような設定ファイル `wp-dependencies.json` が得られます。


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

これで、phpからアセットを一括登録できます。

```php
// This code is in your theme's functions.php
add_action( 'init', function() {
    // Load setting as array.
    $settings = json_decode( file_get_contents( __DIR__ . '/wp-dependencies.json' ), true );
    // Register each setting.
    foreach ( $settings as $setting ) {
        $handle  = $setting['handle'];
        $version = $setting['hash']; // You can also specify @version
        $url     = get_template_directory_uri() . '/' . $setting['path'];
        if ( 'js' === $setting['ext'] ) {
            // Register JavaScript.
            $script_setting = [
            	'in_footer' => $setting['footer'],
            ];
            if ( in_array( $setting['strategy'], [ 'async', 'defer' ], true ) ) {
            	$script_setting['strategy'] = $setting['strategy'];
            }
            wp_register_script( $handle, $url, $setting['deps'], $version, $script_setting );
            // You can do extra settings here.
						// For example, set script translation.
						if ( in_array( 'wp-i18n', $setting['deps'], true ) ) {
							wp_set_script_translation();
						}
        } else {
            // This is CSS.
            wp_register_style( $handle, $url, $setting['deps'], $version, $setting['media'] ); 
        }
    }
} );
```

これで、`wp_enqueue_script( 'my-app-js' )` や `wp_enqueue_style( 'my-blocks-alert-css' )` で任意のスクリプト／スタイルを読み込めます。

## ES Moduleサポート（v3.0.0+）

バージョン3.0.0以降、grab-depsはグローバル登録コードの自動生成を伴うES Module形式をサポートしています。この機能により、WordPressとの互換性を保ちながらモダンなJavaScriptモジュールを書くことができます。

### メリット

- **より良い開発体験**: 標準的なES Module構文で記述できます
- **テストしやすい**: Jestなどのテストフレームワークで簡単にモックやテストができます
- **IDEサポート**: オートコンプリート、型チェック、リファクタリングを完全にサポート
- **単一のコードベース**: 開発／テスト（ES Modules）と本番（グローバル変数）で同じコードを使えます

### 設定

ファイルタイプごとの設定を `package.json` に追加します。

```json
{
  "grabDeps": {
    "namespace": "mylib",
    "js": {
      "srcDir": "src/js",
      "autoHandleGeneration": true,
      "globalExportGeneration": true
    },
    "css": {
      "srcDir": "src/css",
      "autoHandleGeneration": true
    }
  }
}
```

後方互換性のため旧形式も引き続き使用できますが、新しいファイルタイプ別の形式を推奨します。

```json
{
  "grabDeps": {
    "namespace": "mylib",
    "srcDir": "src",
    "autoHandleGeneration": true,
    "globalExportGeneration": true
  }
}
```

#### 設定オプション

| オプション | 必須 | 説明 |
|--------|----------|-------------|
| `namespace` | はい | ライブラリの名前空間プレフィックス（例: `@mylib/utils/date` の場合は "mylib"） |
| `js.srcDir` | いいえ | JavaScriptのソースディレクトリ（デフォルト: "src"） |
| `css.srcDir` | いいえ | CSSのソースディレクトリ（デフォルト: "src"） |
| `js.autoHandleGeneration` | いいえ | フォルダ構成に基づいてJSのハンドル名を自動生成 |
| `css.autoHandleGeneration` | いいえ | フォルダ構成に基づいてCSSのハンドル名を自動生成 |
| `js.globalExportGeneration` | いいえ | ES modules用のグローバル登録コードを生成 |

### ES Modulesを書く

JavaScriptを標準的なES Module形式で記述します。

```javascript
// src/utils/date.js
/*!
 * Date utility functions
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

### 名前空間インポートを使う

設定した名前空間を使ってモジュールをインポートします。

```javascript
// src/app.js
/*!
 * Main application
 * @version 1.0.0
 */

import { formatDate, parseDate } from '@mylib/utils/date';
import { helper } from './helper.js';  // Relative imports work normally

export const initApp = () => {
    const today = new Date();
    console.log('Today:', formatDate(today));
    
    const parsed = parseDate('2023-01-15');
    console.log('Parsed:', parsed);
};

export const getAppVersion = () => {
    return '1.0.0';
};
```

### 生成される出力

`grab-deps dump` を実行すると、ツールは以下を行います。

1. フォルダ構成に基づいて**ハンドル名を自動生成**:
   - `src/utils/date.js` → `mylib-utils-date`
   - `src/app.js` → `mylib-app`

2. 名前空間インポートから**依存関係を自動検出**:
   - `@mylib/utils/date` → `mylib-utils-date` への依存

3. ブラウザ互換性のための**グローバル登録コードを生成**:

```javascript
// Auto-generated global registration code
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
    "globalRegistration": "// Global registration code here..."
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
    "globalRegistration": "// Global registration code here..."
  }
]
```

### WordPressとの統合

生成されたグローバル登録コードをWordPressのテーマ／プラグインに組み込むことで、ES modulesをグローバル変数として利用できるようになります。

```php
// In your theme/plugin
add_action('wp_enqueue_scripts', function() {
    $settings = json_decode(file_get_contents(__DIR__ . '/wp-dependencies.json'), true);
    
    foreach ($settings as $setting) {
        // Register the script normally
        wp_register_script(
            $setting['handle'],
            get_template_directory_uri() . '/' . $setting['path'],
            $setting['deps'],
            $setting['version'],
            ['in_footer' => $setting['footer']]
        );
        
        // Add global registration code if available
        if (!empty($setting['globalRegistration'])) {
            wp_add_inline_script($setting['handle'], $setting['globalRegistration'], 'after');
        }
    }
});
```

### 開発ワークフロー

1. **ES Modulesを書く**: 標準的な `export`/`import` 構文を使用
2. **テストを実行**: JestなどのテストフレームワークをES modulesに対して直接使用
3. **本番用にビルド**: `grab-deps` がWordPress互換のグローバル変数を生成
4. **デプロイ**: WordPressがグローバル登録コード付きでスクリプトを読み込み

このアプローチにより、ES modulesによるモダンな開発体験と、グローバル変数によるWordPress互換性という両方の利点を得られます。

## 高度な機能

### @wordpress/scripts統合によるJavaScriptコンパイル

`grab-deps js` コマンドは、webpack.config.jsを活用した拡張処理により、@wordpress/scriptsの機能を上書きする高度なJavaScriptコンパイル機能を提供します。

**主な機能:**
- **ES6エクスポート問題の解決**: ES6エクスポートのみのファイルがコンパイル後に空になる問題を自動的に処理（Issue #42の修正）
- **グローバル登録コードの生成**: ES modulesをグローバルにアクセス可能な変数に変換
- **Jest環境のサポート**: Node.jsとブラウザの両方に対応するため `globalThis` を使用
- **依存関係の自動検出**: asset.phpファイルから依存関係を抽出
- **階層ディレクトリ処理**: ソースのディレクトリ構成を維持
- **改善された名前空間構造**: ファイル名を含まない、コンポーネントへの直接アクセス

#### 必要なwebpack.config.jsの設定

**⚠️ 重要**: ES moduleの変換とグローバル登録を有効にするには、プロジェクトの `webpack.config.js` を設定する必要があります。

**オプション1: シンプルな設定（推奨）**
```javascript
// webpack.config.js in your project root
const grabDepsConfig = require('@kunoichi/grab-deps/webpack.config.js');
module.exports = grabDepsConfig;
```

**オプション2: 既存の設定を拡張する**
```javascript
// webpack.config.js - if you have existing webpack configuration
const grabDepsConfig = require('@kunoichi/grab-deps/webpack.config.js');
const yourCustomConfig = {
  // Your existing webpack configuration...
};

module.exports = {
  ...grabDepsConfig,
  ...yourCustomConfig
};
```

**オプション3: 上級者向け**
```javascript
// webpack.config.js - if you need full control
const defaultConfig = require('@wordpress/scripts/config/webpack.config');
const path = require('path');

module.exports = {
  ...defaultConfig,
  module: {
    ...defaultConfig.module,
    rules: [
      // Add grab-deps loader before other loaders
      {
        test: /\.m?(j|t)sx?$/,
        exclude: /node_modules/,
        use: [
          {
            loader: path.resolve('./node_modules/@kunoichi/grab-deps/lib/webpack-loaders/namespace-transform-loader.js'),
          },
        ],
        enforce: 'pre',
      },
      // Include all existing rules
      ...defaultConfig.module.rules,
    ],
  },
};
```

#### 名前空間構造

新しい名前空間構造では、ファイル名を除外してコンポーネントにすっきりとアクセスできます。

```javascript
// File: src/js/utils.js
export const formatDate = (date) => date.toISOString();
// Result: globalThis.mylib.formatDate

// File: src/js/components/modal.js  
export const Modal = () => { /* ... */ };
// Result: globalThis.mylib.components.Modal

// Usage in browser/WordPress:
mylib.formatDate(new Date());
mylib.components.Modal();
```

#### Jestテストのサポート

生成されるコードは `window` の代わりに `globalThis` を使用するため、JestやほかのNode.jsテスト環境と互換性があります。

```javascript
// Works in both browser and Jest/Node.js environments
globalThis.mylib = globalThis.mylib || {};
globalThis.mylib.components = Object.assign(globalThis.mylib.components, {
    Modal: Modal,
    Button: Button
});
```

コンパイル処理の詳細な技術情報については、以下を参照してください。
📖 **[アーキテクチャドキュメント](docs/grab-deps-js-architecture.md)**

## サポートされているヘッダー情報

| 名前      | デフォルト                              | 型    | 対象 | 指定可能な値 |
|-----------|--------------------------------------|---------|--------|-----------------|
| @version  | 0.0.0                                | String  | 両方   | 1.0.0           |
| @handle   | 拡張子を除いたファイル名     | String  | 両方   | my-script       |
| @deps     | 空                                | Array   | 両方   | [jquery, my-js] |
| @footer   | True                                 | Boolean | js     | true または false   |
| @strategy | 空                                | String  | css    | defer,async     |
| @media    | all                                  | String  | css    | screen, print   |
| @cssmedia | `@media` と同じ。メディアクエリとの衝突を回避。 | String  | css    | screen, print   |

> [!TIP]
> 1. すべてのファイルに `hash` プロパティが付与されます。これはファイル内容のmd5ハッシュで、`wp_register_(script|style)` の `version` 引数に使うと便利です。
> 2. CSSにメディアクエリが含まれており、grab-depsが意図せずそれを解析してしまう場合は、`@cssmedia` を使って回避できます。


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

最近では、[webpack](https://webpack.js.org/plugins/terser-webpack-plugin/) のような一部のコンパイラ／トランスパイラがライセンスコメントを抽出します。元のファイルが以下のような場合:

```js
/*!
 * Main app file.js
 *
 * @version 2.0.0
 */
console.log( 'Start rendering!' );
```

`file.js` は以下のようにコンパイルされます。

```js
console.log('Start rendering!');
```

そして同じディレクトリに `file.js.LICENSE.txt` が出力されます。

```js
/*!
 * Main app file.js
 *
 * @version 2.0.0
 */
```

このような場合、`@kunoichi/grab-deps` はデフォルトで `.LISENCE.txt` 形式をサポートします。`dumpSetting` の第3引数 `suffix` で他の形式にも対応できます。

```js
// If your JS license will be in `app.js.txt`,
// You can set suffix.
dumpSetting( 'assets', './wp-dependencies.json', '.txt' );
// If your licenses will be other format, specify function.
dumpSetting( 'assets', './wp-dependencies.json', function( path ) {
  // Convert path to your license.txt
  return licensePath;
} );
```

---

<p style="text-align: center;">
&copy; 2019 <a href="https://tarosky.co.jp">TAROSKY</a>
</p>