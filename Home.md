Welcome to the Simple-Blog-3.06 wiki!

The configuration of this [Gadget](https://github.com/gtbu/Typesetter5.2/wiki/Gadgets) is often not quite easy. 
The getgadget-call should be in the sidebar-code of the theme.  

In the bootstrap4-theme ([settings.php](https://github.com/gtbu/Typesetter-5.3-p8/blob/main/themes/Bootstrap4/settings.php)) the gadget is called

// Simple Blog Gadgets in Text Areas
````
ob_start();
gpOutput::GetGadget('Simple_Blog');
$area_content = ob_get_clean();
gpOutput::Area('Simple-Blog-Gadget', $area_content);

ob_start();
gpOutput::GetGadget('Simple_Blog_Categories');
$area_content = ob_get_clean();
gpOutput::Area('Simple-Blog-Categories-Gadget', $area_content);

ob_start();
gpOutput::GetGadget('Simple_Blog_Archives');
$area_content = ob_get_clean();
gpOutput::Area('Simple-Blog-Archives-Gadget', $area_content);
````

Since php8.1 are the obsolete date-time-functions a problem. A [strftime.php](https://github.com/gtbu/Typesetter-5.3-p8/tree/main/include/thirdparty/time)  with the namespace intltime was added.

With the Typesetter 5.3.1 - master of August 25 the [symfony polyfills](https://github.com/gtbu/Typesetter-5.3-p8/tree/main/include/thirdparty/polyfills) add such missing functions.

Here an example of a working configuration:

![Configuration](https://github.com/gtbu/Typesetter5-Versions-Themes-Plugins/blob/main/x_Addons/sblog.jpg)