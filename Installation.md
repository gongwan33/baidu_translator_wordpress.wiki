1. Upload the plugin files to the `/wp-content/plugins/baidu-translator` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress.
3. Use the Settings->BD Translator screen to configure the plugin.
4. You can use shortcode or widget to add Translator with Baidu Service to your page.
    * Shortcode: Add [baidu_translator] to where you want to insert this plugin. Or click the 'Translator' button and choose 'Insert plugin' when editing the posts and pages.

      For Example:

      &lt;html&gt;

      &lt;body&gt;

      &lt;div&gt;

      &lt;h&gt;Supper Site&lt;/h&gt;

      &lt;ul&gt;

      &lt;li&gt;HOME&lt;/li&gt;

      &lt;li&gt;ABOUT US&lt;/li&gt;

      &lt;li&gt;<?php echo do_shortcode('[baidu_translator]')?>&lt;/li&gt;

      &lt;/ul&gt;

      &lt;/div&gt;

      &lt;/body&gt;

      &lt;/html&gt;
    * Widget: Config the widget in Appearance->Widget->BD Translator to add the plugin to the specific part of your page.
5. Set 'no translate' area. Please wrap the content you don't want to translate with the wrapper [notranslate][/notranslate] to tell the plugin not to translate the specific content. For Example: `[notranslate]THE CONTENT YOU DON'T WANT TO TRANSLATE[/notranslate]`