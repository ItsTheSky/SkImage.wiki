With SkImage, you can edit your image with filters.
Here's some example like how to use them, and what's can the result be.

## Black & White
_Turn all colors into black and white pixel_
### Original:
![](https://zupimages.net/up/21/08/6x94.png)
### Result:
![](https://zupimages.net/up/21/08/xjt9.png)
### Code:
```
set {_baw} to black and white {_original}
```

***

## Tinted
_Color the image, with another specific color_
### Original:
![](https://zupimages.net/up/21/08/6x94.png)
### Result:
![](https://zupimages.net/up/21/08/fqlz.png)
### Code:
```
set {_tinted} to colored {_original} with color from rgb 25, 30, 120
```

***

## Darker
_Make an image darker (**Force bigger than 3 will make the image fully black**)_
### Original:
![](https://zupimages.net/up/21/08/6x94.png)
### Result:
![](https://zupimages.net/up/21/08/nxa5.png)
### Code:
```
set {_darker} to darker {_original} with force 1
```

***

## Lighter
_Make an image lighter (**Force bigger than 3 will make the image fully white**)_
### Original:
![](https://zupimages.net/up/21/08/6x94.png)
### Result:
![](https://zupimages.net/up/21/08/ord9.png)
### Code:
```
set {_lighter} to lighter {_original} with force 1
```

***

## Inverted
_Invert all color of the image-
### Original:
![](https://zupimages.net/up/21/08/6x94.png)
### Result:
![](https://zupimages.net/up/21/08/yxlm.png)
### Code:
```
set {_inverted} to inverted {_original}
```