# @kunoichi/grab-deps

WordPress開発におけるjs/cssファイルから依存関係情報を抽出するためのツールセットです。

[日本語（Japanese）](https://github.com/kuno1/grab-deps/wiki/README-ja)も利用可能です。

[![TEST](https://github.com/kuno1/grab-deps/actions/workflows/npm.yml/badge.svg)](https://github.com/kuno1/grab-deps/actions/workflows/npm.yml)

このライブラリは`wp-dependencies.json`をダンプし、js/cssに関する依存関係とパス情報を含みます。

- PHPファイルから依存関係を指定する必要はありません。
- アセットの登録およびキューに追加を自動化できます。

## インストール

```bash
npm install @kunoichi/grab-deps
```

## 使用法

テーマやプラグインのディレクトリ構造が以下のようになっていると仮定します。

```bash
assets
- js
  - main.js
- css
  - style.css
```

[package.json](https://docs.npmjs.com/misc/scripts)のnpmスクリプトまたは[gulpfile.js](https://gulpjs.com/)に以下のタスクを定義します。

### NPMスクリプト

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

`grab-deps-image 'test/src/images/**/*.{jpg,png,gif,svg}' test/dist/images`も利用可能です。詳細はピア依存関係を参照してください。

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

// アセットディレクトリをウォッチします。
gulp.task('watch', function() {
  // アセットの変更をウォッチしてダンプします。
  gulp.watch(['assets/**/*.css', 'assets/**/*.js'], gulp.task('dump'));
});
```

これでアセットディレクトリで行ったどんな変更でも、最新のダンプ情報を取得できます。

## WordPressでのアセットの登録

テーマフォルダに`assets/js/app.js`があると仮定します。
ライセンスコメントに@paramsを追加します。

```js
/*!
 * 私のプラグインのメイン JS
 * 
 * @handle my-plugin-app
 * @version 2.1.0
 * @footer false
 * @deps jquery, jquery-masonry, wp-i18n
 */
console.log('このスクリプトはjQuery Masonryを実行します。');
```

これで、設定ファイル`wp-dependencies.json`を以下のように取得できます。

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
// このコードはテーマのfunctions.phpにあります。
add_action('init', function() {
    // 配列として設定を読み込みます。
    $settings = json_decode(file_get_contents(__DIR__ . '/wp-dependencies.json'), true);
    // 各設定を登録します。
    foreach ($settings as $setting) {
        $handle  = $setting['handle'];
        $version = $setting['hash']; // @versionを指定することもできます
        $url     = get_template_directory_uri() . '/' . $setting['path'];
        if ('js' === $setting['ext']) {
            // JavaScriptを登録します。
            $script_setting = [
            	'in_footer' => $setting['footer'],
            ];
            if (in_array($setting['strategy'], ['async', 'defer'], true)) {
            	$script_setting['strategy'] = $setting['strategy'];
            }
            wp_register_script($handle, $url, $deps, $version, $setting['footer']);
            // ここで追加の設定が可能です。
        } else {
            // これはCSSです。
            wp_register_style($handle, $url, $deps, $version, $setting['media']); 
        }
    }
});
```

これで、`wp_enqueue_script('my-app-js')`または`wp_enqueue_style('my-blocks-alert-css')`を使って任意のスクリプト/スタイルをキューに追加できます。

## サポートされているヘッダー情報

| 名称       | デフォルト                          | タイプ    | 対象   | 可能な値          |
|------------|-------------------------------------|-----------|--------|-------------------|
| @version   | 0.0.0                               | 文字列   | 両方   | 1.0.0             |
| @handle    | 拡張子なしのベースファイル名      | 文字列   | 両方   | my-script         |
| @deps      | 空                                  | 配列     | 両方   | [jquery, my-js]   |
| @footer    | 真                                  | ブール   | js     | trueまたはfalse   |
| @strategy  | 空                                  | 文字列   | css    | defer, async      |
| @media     | all                                 | 文字列   | css    | screen, print     |
| @cssmedia  | `@media`と同じ。メディアクエリを避ける。 | 文字列   | css    | screen, print     |

> [!TIP]
> 1. すべてのファイルには`hash`プロパティがあります。これはファイルの内容のmd5ハッシュで、`wp_register_(script|style)`の`version`引数の役に立ちます。
> 2. CSSにメディアクエリが含まれていて、grab-depsが意図せず解析した場合、`@cssmedia`を使用して回避できます。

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

近年、[webpack](https://webpack.js.org/plugins/terser-webpack-plugin/)などの一部のコンパイラー/トランスパイラーは、ライセンスコメントを抽出します。元が以下のような場合：

```js
/*!
 * メインアプリファイル.js
 *
 * @version 2.0.0
 */
console.log('描画を開始します！');
```

`ファイル.js`は以下のようにコンパイルされます。

```js
console.log('描画を開始します！');
```

同じディレクトリに、`ファイル.js.LICENSE.txt`がエクスポートされます。

```js
/*!
 * メインアプリファイル.js
 *
 * @version 2.0.0
 */
```

そのような場合、`@kunoichi/grab-deps`はデフォルトで`.LICENSE.txt`形式をサポートします。`dumpSetting`の3番目の引数`suffix`で他の形式をサポートします。

```js
// JSのライセンスが`app.js.txt`にある場合、
// サフィックスを設定できます。
dumpSetting('assets', './wp-dependencies.json', '.txt');
// ライセンスが他の形式の場合、関数を指定します。
dumpSetting('assets', './wp-dependencies.json', function(path) {
  // パスをあなたのlicense.txtに変換します。
  return licensePath;
});
```

---

<p style="text-align: center;">
&copy; 2019 <a href="https://tarosky.co.jp">TAROSKY</a>
</p>