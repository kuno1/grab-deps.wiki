# @kunoichi/grab-deps

WordPress開発におけるjs/cssファイルから依存関係情報を抽出するためのツールセットです。

[日本語（Japanese）](https://github.com/kuno1/grab-deps/wiki/README-ja)も利用可能です。

[![TEST](https://github.com/kuno1/grab-deps/actions/workflows/npm.yml/badge.svg)](https://github.com/kuno1/grab-deps/actions/workflows/npm.yml)

このライブラリは`wp-dependencies.json`をダンプし、js/cssに関する依存関係とパス情報を含みます。

- phpファイルから依存関係を指定する必要はありません。
- アセットの登録とエンキューを自動化することができます。

## インストール

```bash
npm install @kunoichi/grab-deps
```

## 使用法

あなたのテーマ/pluginのディレクトリ構造が以下のようになっていると仮定します：

```bash
assets
- js
  - main.js
- css
  - style.css
```

以下のタスクをあなたの[npmスクリプト](https://docs.npmjs.com/misc/scripts)または[gulpfile.js](https://gulpjs.com/)に定義します。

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

`grab-deps-image 'test/src/images/**/*.{jpg,png,gif,svg}' test/dist/images`も利用できます。詳細はピア依存関係を参照してください。

### Gulp

```js
// gulpfile.js
const gulp = require('gulp');
const { dumpSetting } = require('@kunoichi/grab-deps');

// ダンプタスク。
gulp.task('dump', function(done) {
  dumpSetting('assets');
  done();
});

// アセットディレクトリを監視する。
gulp.task('watch', function() {
  // アセットの変更を監視し、ダンプする。
  gulp.watch(['assets/**/*.css', 'assets/**/*.js'], gulp.task('dump'));
});
```

これで、アセットディレクトリに行った変更に応じて、更新されたダンプ情報を取得できます。

## WordPressでアセットを登録する

テーマフォルダに`assets/js/app.js`があると仮定します。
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
console.log('このスクリプトはjQuery Masonryを実行します。');
```

@paramsをライセンスコメントに追加した後、前に設定したスクリプトを実行します。
```
npm run dump
```
そうすると、以下のような設定ファイル`wp-dependencies.json`が得られます。

```json
[
  {
    "handle": "my-plugin",
    "version": "2.1.0",
    "path": "assets/js/app.js",
    "hash": "5e84fd5b5817a6397aeef4240afeb97a",
    "deps": ["jquery", "jquery-masonry", "wp-i18n"],
    "ext": "js",
    "footer": true,
    "media": "all"
  }
]
```

これで、phpを通じてアセットを一括登録できます。

```php
// このコードはあなたのテーマのfunctions.phpに入ります
add_action('init', function() {
    // 設定を配列として読み込む。
    $settings = json_decode(file_get_contents(__DIR__ . '/wp-dependencies.json'), true);
    // 各設定を登録する。
    foreach ($settings as $setting) {
        $handle  = $setting['handle'];
        $version = $setting['hash']; // @versionを指定することもできます
        $url     = get_template_directory_uri() . '/' . $setting['path'];
        if ('js' === $setting['ext']) {
            // JavaScriptを登録する。
            $script_setting = [
            	'in_footer' => $setting['footer'],
            ];
            if (in_array($setting['strategy'], ['async', 'defer'], true)) {
            	$script_setting['strategy'] = $setting['strategy'];
            }
            wp_register_script($handle, $url, $setting['deps'], $version, $script_setting);
            // ここで追加の設定も行えます。
			// 例えば、スクリプトの翻訳を設定します。
			if (in_array('wp-i18n', $setting['deps'], true)) {
				wp_set_script_translation();
			}
        } else {
            // これはCSSです。
            wp_register_style($handle, $url, $setting['deps'], $version, $setting['media']);
        }
    }
});
```

これで、`wp_enqueue_script('my-app-js')`または`wp_enqueue_style('my-blocks-alert-css')`を使って、好きなスクリプト/スタイルをエンキューできます。

## ESモジュールサポート (v3.0.0+)

バージョン3.0.0以降、grab-depsは自動グローバル登録コード生成を伴うESモジュールフォーマットをサポートしています。この機能を用いることで、WordPressとの互換性を保持しながらモダンなJavaScriptモジュールを書くことができます。

### 利点

- **より良い開発体験**: 標準のESモジュール構文で記述
- **テストフレンドリー**: Jestや他のテストフレームワークを用いた簡単なモッキングとテスト
- **IDEサポート**: 完全なオートコンプリート、タイプチェック、リファクタリングサポート
- **単一コードベース**: 開発/テスト（ESモジュール）と本番（グローバル変数）で同じコードを使用

### 設定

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

レガシー互換性のために、古いフォーマットも使用可能ですが、新しいファイルタイプ特有のフォーマットを推奨します。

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
|------------|------|------|
| `namespace` | はい | ライブラリの名前空間プレフィックス（例: `@mylib/utils/date` のための"mylib"） |
| `js.srcDir` | いいえ | JavaScriptソースディレクトリ（デフォルト: "src"） |
| `css.srcDir` | いいえ | CSSソースディレクトリ（デフォルト: "src"） |
| `js.autoHandleGeneration` | いいえ | フォルダ構造に基づいてJSハンドル名を自動生成 |
| `css.autoHandleGeneration` | いいえ | フォルダ構造に基づいてCSSハンドル名を自動生成 |
| `js.globalExportGeneration` | いいえ | ESモジュール用のグローバル登録コードを生成 |

### ESモジュールの作成

標準ESモジュールフォーマットでJavaScriptを書く：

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
import { helper } from './helper.js';  // 相対インポートも通常通り機能します

export const initApp = () => {
    const today = new Date();
    console.log('今日:', formatDate(today));
    
    const parsed = parseDate('2023-01-15');
    console.log('パースされた日付:', parsed);
};

export const getAppVersion = () => {
    return '1.0.0';
};
```

### 生成された出力

`grab-deps dump`を実行すると、ツールは以下を行います：

1. **フォルダ構造に基づいてハンドル名を自動生成**:
   - `src/utils/date.js` → `mylib-utils-date`
   - `src/app.js` → `mylib-app`

2. **名前空間インポートから依存関係を自動検出**:
   - `@mylib/utils/date` → `mylib-utils-date`の依存関係

3. **ブラウザ互換性のためにグローバル登録コードを生成**:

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

### WordPress統合

生成されたグローバル登録コードは、WordPressテーマ/プラグインに含めることでESモジュールをグローバル変数として利用可能にします。

```php
// あなたのテーマ/プラグインで
add_action('wp_enqueue_scripts', function() {
    $settings = json_decode(file_get_contents(__DIR__ . '/wp-dependencies.json'), true);
    
    foreach ($settings as $setting) {
        // 通常通りスクリプトを登録
        wp_register_script(
            $setting['handle'],
            get_template_directory_uri() . '/' . $setting['path'],
            $setting['deps'],
            $setting['version'],
            ['in_footer' => $setting['footer']]
        );
        
        // グローバル登録コードが利用可能であれば追加
        if (!empty($setting['globalRegistration'])) {
            wp_add_inline_script($setting['handle'], $setting['globalRegistration'], 'after');
        }
    }
});
```

### 開発ワークフロー

1. **ESモジュールを作成**: 標準の`export`/`import`構文を使用
2. **テストを実行**: Jestや他のテストフレームワークでESモジュールに直接テスト
3. **本番用にビルド**: `grab-deps`がWordPress互換のグローバル変数を生成
4. **デプロイ**: WordPressがグローバル登録コードを持つスクリプトを読み込む

このアプローチは、モダンな開発体験とWordPress互換性を両立させる最良の方法です。

## 高度な機能

### @wordpress/scripts統合によるJavaScriptコンパイル

`grab-deps js`コマンドは、@wordpress/scriptsの機能をオーバーライドしながら、webpack.config.jsを介して高度なJavaScriptコンパイル機能を提供します。

**主な機能:**
- **ES6エクスポート問題の解決**: ES6のみのエクスポートからの空のコンパイルファイルを自動的に処理（Issue #42の修正）
- **グローバル登録コードの生成**: ESモジュールをグローバルにアクセス可能な変数に変換  
- **Jest環境サポート**: Node.jsおよびブラウザ互換性のために`globalThis`を使用
- **依存関係の自動検出**: asset.phpファイルから依存関係を抽出
- **階層ディレクトリ処理**: ソースディレクトリ構造を維持
- **改善された名前空間構造**: ファイル名の混乱なしにコンポーネントに直接アクセス

#### 必要なwebpack.config.jsのセットアップ

**⚠️ 重要**: ESモジュールの変換とグローバル登録を有効にするには、プロジェクトの`webpack.config.js`を構成する必要があります。

**オプション1: シンプルなセットアップ（推奨）**
```javascript
// プロジェクトルートのwebpack.config.js
const grabDepsConfig = require('@kunoichi/grab-deps/webpack.config.js');
module.exports = grabDepsConfig;
```

**オプション2: 既存の設定の拡張**
```javascript
// webpack.config.js - 既存のwebpack設定があれば
const grabDepsConfig = require('@kunoichi/grab-deps/webpack.config.js');
const yourCustomConfig = {
  // あなたの既存のwebpack設定...
};

module.exports = {
  ...grabDepsConfig,
  ...yourCustomConfig
};
```

**オプション3: 高度なユーザー向け**
```javascript
// webpack.config.js - 完全な制御が必要な場合
const defaultConfig = require('@wordpress/scripts/config/webpack.config');
const path = require('path');

module.exports = {
  ...defaultConfig,
  module: {
    ...defaultConfig.module,
    rules: [
      // 他のローダーの前にgrab-depsローダーを追加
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
      // 既存のルールをすべて含める
      ...defaultConfig.module.rules,
    ],
  },
};
```

#### 名前空間構造

新しい名前空間構造は、ファイル名を排除してクリーンなコンポーネントアクセスを実現します：

```javascript
// ファイル: src/js/utils.js
export const formatDate = (date) => date.toISOString();
// 結果: globalThis.mylib.formatDate

// ファイル: src/js/components/modal.js  
export const Modal = () => { /* ... */ };
// 結果: globalThis.mylib.components.Modal

// ブラウザ/WordPressでの使用:
mylib.formatDate(new Date());
mylib.components.Modal();
```

#### Jestテストサポート

生成されたコードは、テスト環境での`window`の代わりに`globalThis`を使用しているため、Jestおよび他のNode.jsテスト環境との互換性があります：

```javascript
// ブラウザとJest/Node.js環境の両方で動作します
globalThis.mylib = globalThis.mylib || {};
globalThis.mylib.components = Object.assign(globalThis.mylib.components, {
    Modal: Modal,
    Button: Button
});
```

詳細な技術情報は以下を参照してください：
📖 **[アーキテクチャドキュメント](docs/grab-deps-js-architecture.md)**

## サポートされるヘッダー情報

| 名前      | デフォルト                          | 型      | 対象   | 可能な値           |
|-----------|--------------------------------------|---------|--------|---------------------|
| @version  | 0.0.0                                | 文字列  | 両方   | 1.0.0                |
| @handle   | 拡張子なしのベースファイル名       | 文字列  | 両方   | my-script           |
| @deps     | 空                                  | 配列    | 両方   | [jquery, my-js]     |
| @footer   | true                                 | ブール値 | js     | trueまたはfalse     |
| @strategy | 空                                  | 文字列  | css    | defer,async         |
| @media    | all                                  | 文字列  | css    | screen, print       |
| @cssmedia | `@media`と同じ。メディアクエリは避ける。 | 文字列  | css    | screen, print       |

> [!TIP]
> 1. すべてのファイルには`hash`プロパティがあります。これはファイル内容のmd5ハッシュで、`wp_register_(script|style)`の`version`引数に便利です。
> 2. CSSにメディアクエリが含まれていて、grab-depsが意図せずそれを解析した場合は、`@cssmedia`を使用して回避できます。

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

最近、webpackなどの一部のコンパイラ/トランスパイラはライセンスコメントを抽出しています。元が以下のような場合：

```js
/*!
 * メインアプリファイル.js
 *
 * @version 2.0.0
 */
console.log('レンダリングを開始！');
```

`file.js`は以下のようにコンパイルされます。

```js
console.log('レンダリングを開始！');
```

同じディレクトリに、`file.js.LICENSE.txt`がエクスポートされます。

```js
/*!
 * メインアプリファイル.js
 *
 * @version 2.0.0
 */
```

そのため、`@kunoichi/grab-deps`はデフォルトで`.LICENSE.txt`フォーマットをサポートします。`dumpSetting`の3番目の引数`suffix`は他のフォーマットをサポートします。

```js
// あなたのJSライセンスが`app.js.txt`にある場合、
// サフィックスを設定できます。
dumpSetting('assets', './wp-dependencies.json', '.txt');

// あなたのライセンスが他のフォーマットである場合は、関数を指定します。
dumpSetting('assets', './wp-dependencies.json', function(path) {
  // ライセンス.txtへのパスを変換します
  return licensePath;
});
```

---

<p style="text-align: center;">
&copy; 2019 <a href="https://tarosky.co.jp">TAROSKY</a>
</p>