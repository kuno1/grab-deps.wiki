# @kunoichi/grab-deps

WordPress開発におけるjs/cssファイルから依存関係情報を抽出するためのツールセットです。

[日本語（Japanese）](https://github.com/kuno1/grab-deps/wiki/README-ja) も利用可能です。

[![TEST](https://github.com/kuno1/grab-deps/actions/workflows/npm.yml/badge.svg)](https://github.com/kuno1/grab-deps/actions/workflows/npm.yml)

このライブラリは、js/cssに関する依存関係とパス情報を含む`wp-dependencies.json`を出力します。

- phpファイルから依存関係を指定する必要はありません。
- アセットの登録とエンキューを自動化できます。

## インストール

```bash
npm install @kunoichi/grab-deps
```

## 使用方法

あなたのテーマ/プラグインのディレクトリ構造が以下のようになっていると仮定します。

```bash
assets
- js
  - main.js
- css
  - style.css
```

以下のタスクをあなたの[npmスクリプト](https://docs.npmjs.com/misc/scripts)や[gulpfile.js](https://gulpjs.com/)に定義します。

### NPMスクリプト

バージョン2.0.0以降、CLIインターフェースが利用可能です。
[@wordpress/scripts](https://www.npmjs.com/package/@wordpress/scripts)を使用してJavaScriptをトランスパイルする必要がある場合は、依存関係を追加します。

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
const gulp = require('gulp');
const { dumpSetting } = require('@kunoichi/grab-deps');

// ダンプタスク
gulp.task('dump', function(done) {
  dumpSetting('assets');
  done();
});

// アセットディレクトリを監視
gulp.task('watch', function() {
  // アセットの変更を監視し、ダンプ
  gulp.watch(['assets/**/*.css', 'assets/**/*.js'], gulp.task('dump'));
});
```

これで、アセットディレクトリに対する変更があった場合に、更新されたダンプ情報を取得できます。

## WordPressでのアセットの登録

テーマフォルダ内に`assets/js/app.js`があると仮定しましょう。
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

ライセンスコメントに@paramsを追加した後、以前に設定したスクリプトを実行します。
```
npm run dump
```
すると、以下のような設定ファイル`wp-dependencies.json`が作成されます。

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

これで、phpを通じて一括でアセットを登録できます。

```php
// このコードはテーマのfunctions.phpにあります。
add_action('init', function() {
    // 配列として設定を読み込む。
    $settings = json_decode(file_get_contents(__DIR__ . '/wp-dependencies.json'), true);
    // 各設定を登録。
    foreach ($settings as $setting) {
        $handle  = $setting['handle'];
        $version = $setting['hash']; // @versionを指定することもできます。
        $url     = get_template_directory_uri() . '/' . $setting['path'];
        if ('js' === $setting['ext']) {
            // JavaScriptを登録。
            $script_setting = [
                'in_footer' => $setting['footer'],
            ];
            if (in_array($setting['strategy'], ['async', 'defer'], true)) {
                $script_setting['strategy'] = $setting['strategy'];
            }
            wp_register_script($handle, $url, $setting['deps'], $version, $script_setting);
            // ここで追加の設定を行うことができます。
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

これで、`wp_enqueue_script('my-app-js')`または`wp_enqueue_style('my-blocks-alert-css')`を使用して、任意のスクリプト/スタイルをエンキューできます。

## ESモジュールサポート (v3.0.0+)

バージョン3.0.0以降、grab-depsは自動グローバル登録コード生成とともにESモジュール形式をサポートしています。この機能により、WordPressとの互換性を維持しながら、最新のJavaScriptモジュールを書くことができます。

### 利点

- **より良い開発体験**: 標準ESモジュール構文を使用
- **テストしやすい**: Jestや他のテスティングフレームワークを用いたモックやテストが容易
- **IDEサポート**: 完全なオートコンプリート、型チェック、リファクタリングサポート
- **単一のコードベース**: 開発/テスト（ESモジュール）と本番（グローバル変数）で同じコードを使用

### 設定

ファイルタイプ固有の設定を持つ`package.json`に設定を追加します。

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

レガシー互換性のために、従来の形式も使用可能ですが、新しいファイルタイプ固有の形式が推奨されます。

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
|------------|-------|------|
| `namespace` | はい | ライブラリの名前空間プレフィックス（例: `@mylib/utils/date`の場合は"mylib"） |
| `js.srcDir` | いいえ | JavaScriptソースディレクトリ（デフォルト: "src"） |
| `css.srcDir` | いいえ | CSSソースディレクトリ（デフォルト: "src"） |
| `js.autoHandleGeneration` | いいえ | フォルダー構造に基づいてJSハンドル名を自動生成 |
| `css.autoHandleGeneration` | いいえ | フォルダー構造に基づいてCSSハンドル名を自動生成 |
| `js.globalExportGeneration` | いいえ | ESモジュール用のグローバル登録コードを生成 |

### ESモジュールの記述

標準のESモジュール形式でJavaScriptを記述します：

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

設定した名前空間を使用してモジュールをインポートします：

```javascript
// src/app.js
/*!
 * メインアプリケーション
 * @version 1.0.0
 */

import { formatDate, parseDate } from '@mylib/utils/date';
import { helper } from './helper.js';  // 相対インポートは通常通り機能します

export const initApp = () => {
    const today = new Date();
    console.log('今日:', formatDate(today));
    
    const parsed = parseDate('2023-01-15');
    console.log('解析した日付:', parsed);
};

export const getAppVersion = () => {
    return '1.0.0';
};
```

### 生成される出力

`grab-deps dump`を実行すると、ツールは以下のことを行います。

1. **フォルダー構造に基づいてハンドル名を自動生成**:
   - `src/utils/date.js` → `mylib-utils-date`
   - `src/app.js` → `mylib-app`

2. **名前空間インポートから依存関係を自動検出**:
   - `@mylib/utils/date` → `mylib-utils-date`依存関係

3. **ブラウザ互換性のためのグローバル登録コードを生成**:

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

生成されたグローバル登録コードは、WordPressテーマやプラグインに含めることで、ESモジュールをグローバル変数として利用できるようにします。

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
        
        // グローバル登録コードがあれば追加
        if (!empty($setting['globalRegistration'])) {
            wp_add_inline_script($setting['handle'], $setting['globalRegistration'], 'after');
        }
    }
});
```

### 開発ワークフロー

1. **ESモジュールの記述**: 標準の`export`/`import`構文を使用
2. **テストの実行**: Jestや他のテスティングフレームワークをESモジュールに直接使用
3. **本番用にビルド**: `grab-deps`がWordPress互換のグローバル変数を生成
4. **デプロイ**: WordPressがグローバル登録コードを含むスクリプトを読み込む

このアプローチにより、最新の開発体験とWordPressとの互換性の両方を手に入れることができます。

## 高度な機能

### @wordpress/scripts統合によるJavaScriptコンパイル

`grab-deps js`コマンドは@wordpress/scriptsの機能をオーバーライドし、webpack.config.jsを活用した高度なJavaScriptコンパイル機能を提供します。

**主な機能:**
- **ES6エクスポートの問題解決**: ES6のみのエクスポートから出力される空のコンパイルファイルを自動的に処理
- **グローバル登録コード生成**: ESモジュールをグローバルにアクセス可能な変数に変換
- **依存関係の自動検出**: asset.phpファイルから依存関係を抽出
- **階層的なディレクトリ処理**: ソースディレクトリ構造を保持

コンパイルプロセスに関する詳細な技術情報については、以下を参照してください：
📖 **[アーキテクチャドキュメント](docs/grab-deps-js-architecture.md)**

## サポートされているヘッダー情報

| 名称      | デフォルト                            | タイプ    | 対象   | 可能な値   |
|-----------|--------------------------------------|---------|--------|-----------|
| @version  | 0.0.0                                | 文字列  | 両方   | 1.0.0     |
| @handle   | 拡張子なしの基本ファイル名         | 文字列  | 両方   | my-script |
| @deps     | 空                                   | 配列    | 両方   | [jquery, my-js] |
| @footer   | 真                                   | ブール  | js     | trueまたはfalse   |
| @strategy | 空                                   | 文字列  | css    | defer,async |
| @media    | all                                  | 文字列  | css    | screen, print   |
| @cssmedia | `@media`と同じ。メディアクエリを避ける。 | 文字列  | css    | screen, print   |

> [!TIP]
> 1. すべてのファイルには`hash`プロパティがあります。これはファイル内容のmd5ハッシュで、`wp_register_(script|style)`の`version`引数に便利に使用できます。
> 2. CSSにメディアクエリが含まれており、grab-depsが意図せず解析した場合は、`@cssmedia`を使用してそれを回避できます。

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

最近、webpackのような一部のコンパイラ/トランスパイラはライセンスコメントを抽出します。元のファイルが以下のような場合：

```js
/*!
 * メインアプリファイル.js
 *
 * @version 2.0.0
 */
console.log('レンダリングを開始します！');
```

`file.js`は以下のようにコンパイルされます：

```js
console.log('レンダリングを開始します！');
```

同じディレクトリ内に、`file.js.LICENSE.txt`がエクスポートされます。

```js
/*!
 * メインアプリファイル.js
 *
 * @version 2.0.0
 */
```

この場合、`@kunoichi/grab-deps`はデフォルトで.LICENSE.txt形式をサポートします。`dumpSetting`の3番目の引数`suffix`で他のフォーマットをサポートしています。

```js
// もしJSライセンスが`app.js.txt`に入る場合、
// サフィックスを設定できます。
dumpSetting('assets', './wp-dependencies.json', '.txt');
// 他の形式のライセンスがある場合、関数を指定します。
dumpSetting('assets', './wp-dependencies.json', function(path) {
  // パスをあなたのlicense.txtに変換
  return licensePath;
});
```

---

<p style="text-align: center;">
&copy; 2019 <a href="https://tarosky.co.jp">TAROSKY</a>
</p>