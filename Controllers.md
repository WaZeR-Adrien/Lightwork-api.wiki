## How to create Controller ?
Create a controller class like Article and create the méthodes what you want:
```php
<?php
namespace Controllers;

class Article extends Controller {

    public static function remove(Request $request, Response $response)
    {
        $article = new Article($request->getParams()->id);

        $article->remove();

        return $response->render('S_D001')->toJson();
    } 

}
```

The parameters $request and $response are required. For more information you can check the [Request](https://github.com/WaZeR-Adrien/Lightwork-api/wiki/Request) and [Response](https://github.com/WaZeR-Adrien/Lightwork-api/wiki/Response) documentation. 