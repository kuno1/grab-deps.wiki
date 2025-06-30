# @kunoichi/grab-deps

WordPress開発におけるjs/cssファイルから依存関係情報を抽出するためのツールセットです。

[日本語（Japanese）](https://github.com/kuno1/grab-deps/wiki/README-ja)でも利用可能です。

[![TEST](https://github.com/kuno1/grab-deps/actions/workflows/npm.yml/badge.svg)](https://github.com/kuno1/grab-deps/actions/workflows/npm.yml)

このライブラリは、js/cssに関する依存関係とパス情報を含む `wp-dependencies.json` をダンプします。

- PHPファイルから依存関係を指定する必要はありません。
- アセットの登録とエンキューを自動化できます。

## インストール

```bash
npm install @kunoichi/grab-deps
```

## 使用方法

あなたのテーマ/プラグインのディレクトリ構造が以下のようだと仮定します。

```bash
assets
- js
  - main.js
- css
  - style.css
```

以下のタスクをあなたの[npmスクリプト](https://docs.npmjs.com/misc/scripts)または[gulpfile.js](https://gulpjs.com/)に定義します。

### NPM スクリプト

バージョン2.0.0以降、CLIインターフェースが利用可能です。
[@wordpress/scripts](https://www.npmjs.com/package/@wordpress/scripts)を使用してJavaScriptのトランスパイルが必要な場合は、依存関係を追加します。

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

`grab-deps-image 'test/src/images/**/*.{jpg,png,gif,svg}' test/dist/images` も利用可能です。詳細についてはピア依存関係を参照してください。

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

// アセットディレクトリを監視。
gulp.task('watch', function() {
  // アセットの変更を監視し、ダンプします。
  gulp.watch(['assets/**/*.css', 'assets/**/*.js'], gulp.task('dump'));
});
```

これで、アセットディレクトリに対する変更に応じて、更新されたダンプ情報を取得できます。

## WordPressでのアセットの登録

あなたのテーマフォルダに`assets/js/app.js`があると仮定します。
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

ライセンスコメントに@paramsを追加した後、前に設定したスクリプトを実行します。
```
npm run dump
```
これにより、次のような設定ファイル`wp-dependencies.json`が得られます。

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

これで、PHPを通じてアセットを一括登録できます。

```php
// このコードはあなたのテーマのfunctions.php内にあります
add_action('init', function() {
    // 配列として設定をロードします。
    $settings = json_decode(file_get_contents(__DIR__ . '/wp-dependencies.json'), true);
    // 各設定を登録します。
    foreach ($settings as $setting) {
        $handle  = $setting['handle'];
        $version = $setting['hash']; // @versionも指定できます
        $url     = get_template_directory_uri() . '/' . $setting['path'];
        if ('js' === $setting['ext']) {
            // JavaScriptを登録します。
            $script_setting = [
                'in_footer' => $setting['footer'],
            ];
            if (in_array($setting['strategy'], ['async', 'defer'], true)) {
                $script_setting['strategy'] = $setting['strategy'];
            }
            wp_register_script($handle, $url, $setting['deps'], $version, $script_setting);
            // ここで追加設定を行うことができます。
        } else {
            // これはCSSです。
            wp_register_style($handle, $url, $setting['deps'], $version, $setting['media']);
        }
    }
});
```

これで、`wp_enqueue_script('my-app-js')`や`wp_enqueue_style('my-blocks-alert-css')`で任意のスクリプト／スタイルをエンキューできます。

## サポートされているヘッダー情報

| 名前       | デフォルト                        | 型      | 対象    | 可能な値            |
|------------|-----------------------------------|---------|---------|---------------------|
| @version   | 0.0.0                             | 文字列  | 両方    | 1.0.0               |
| @handle    | 拡張子なしの基本ファイル名       | 文字列  | 両方    | my-script           |
| @deps      | 空                                | 配列    | 両方    | [jquery, my-js]     |
| @footer    | true                              | ブール  | js      | trueまたはfalse     |
| @strategy  | 空                                | 文字列  | css     | defer, async        |
| @media     | all                               | 文字列  | css     | screen, print       |
| @cssmedia  | `@media`と同じ。メディアクエリを回避する | 文字列  | css     | screen, print       |

> [!TIP]
> 1. すべてのファイルには`hash`プロパティがあります。これはファイルコンテンツのmd5ハッシュで、`wp_register_(script|style)`の`version`引数に役立ちます。
> 2. CSSにメディアクエリが含まれている場合で、grab-depsが意図せずそれを解析した場合、`@cssmedia`を使用して回避できます。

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

### ライセンス文

最近、[webpack](https://webpack.js.org/plugins/terser-webpack-plugin/)などのコンパイラ/トランスパイラはライセンスコメントを抽出します。元が以下のようであれば：

```js
/*!
 * Main app file.js
 *
 * @version 2.0.0
 */
console.log('描画を開始します！');
```

`file.js`は以下のようにコンパイルされます。

```js
console.log('描画を開始します！');
```

同じディレクトリに`file.js.LICENSE.txt`がエクスポートされます。

```js
/*!
 * Main app file.js
 *
 * @version 2.0.0
 */
```

このような場合、`@kunoichi/grab-deps`はデフォルトで`.LICENSE.txt`形式をサポートします。3番目の引数`suffix`の`dumpSetting`は他の形式をサポートします。

```js
// JSライセンスが`app.js.txt`にある場合、
// サフィックスを設定できます。
dumpSetting('assets', './wp-dependencies.json', '.txt');
// ライセンスが他の形式である場合、関数を指定します。
dumpSetting('assets', './wp-dependencies.json', function(path) {
  // パスをあなたのlicense.txtに変換
  return licensePath;
});
```

---

<p style="text-align: center;">
&copy; 2019 <a href="https://tarosky.co.jp">TAROSKY</a>
</p>