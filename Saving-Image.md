You can save image with **any** extension type.
The Java encoder will save it as default as `png`, so even if the file is called `test.txt`, the image will be under `png` and continue working if opened in an image editor.

***

If the file where you wanna save your image already exist, **by default**, SkImage will stop and warn in the console.
You can turn down the Override saving security in the `plugins/SkImage/configl.yml` file.

***

To save an image, simply specify the image and the path to the file.
To keep our example, let's save our image in `plugins/image.png`:
```vbs
command image:
    trigger:
        set {_image} to new image with size 150, 150
        set {_font} to new font style with name "Arial Black" and with size 16
        draw "Hello World" with font {_font} at 50, 50 with color from rgb 165, 8, 139 on {_image}
        save image {_image} to file "plugins/image.png"
```
And by doing `/image` in the console or in the game, the image will be created is:

![Example Image](https://media.discordapp.net/attachments/693461871843606528/796398679610490900/image.png)