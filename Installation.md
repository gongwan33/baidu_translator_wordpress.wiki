1. Upload the plugin files to the `/wp-content/plugins/baidu-translator` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress.
3. Use the Settings->BaiDu Translator screen to configure the plugin.
4. You can use shortcode or widge to add BaiDu Translator to your page.
    * Shotcode: Add [baidu_translator] to the place you want insert this plugin. Or click 'Translator' button and choose 'Insert plugin' when editing the posts and pages.
      For Example:<nowiki>
      <html>
      <body>
      <div>
          <h>Supper Site</h>
	          <ul>
		          <li>HOME</li>
			      <li>ABOUT US</li>
			      <li>[baidu_translator]</li>
		      </ul>
          </div>
      </body>
      </html></nowiki>
    * Widget: Config the widget in Appearance->Widget->BaiDu Translator to add the plugin to the specific part of your page.
5. Set 'no translate' area. Please wrap the content you don't want to translate with the wrapper [notranslate][/notranslate] to tell the plugin not to translate the specific content. For Example: `[notranslate]THE CONTENT YOU DON'T WANT TO TRANSLATE[/notranslate]`