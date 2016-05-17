## Creating a simple blog
To create a simple blog we need add only 4 files to the shipped framework.
```
ROOT
|-- app
   |-- controller
      |-- BlogController
   |-- model
      |-- BlogModel
   |-- routes
      |-- blog.php
|-- config
   |-- database.json
```

Lets look at this on a per file basis and make a super simple blog.

- *config/database.json* Here we set our database name, username and password to overwrite the values provided by the framework. We can set host and port as well, these default to localhost and 3306 respectively.
```
#!json
{
    "default": {
        "name": "MyDatabase",
        "user": "username",
        "pass": "p@55w0rd",
    }
}
```

- *app/routes/blog.php* here we set our routing information
```
#!php
<?php
$aRoutes[] = [
    'pattern'       => '#^view_post/(\d+)/?$#i',
    'controller'    => 'App\Controller\BlogController',
    'dependencies'  => ['App\Model\BlogModel'],
    'method'        => 'viewPost',
    'args'          => [1]
];
```

- *app/model/BlogModel.php* here we create our model, defining just the table, the parent gives us create, update, select abilities
```
#!php
<?php

namespace App\Model;

use Dero\Data\BaseModel;

class BlogModel extends BaseModel
{
    const TABLE_NAME = 'post';

    const COLUMNS = [
        'id' => [
            COL_TYPE => COL_TYPE_INTEGER,
            KEY_TYPE => KEY_TYPE_PRIMARY,
            DB_REQUIRED => false,
            DB_EXTRA => [
                DB_AUTO_INCREMENT
            ]
        ],
        'title' => [
            COL_TYPE => COL_TYPE_STRING,
            KEY_TYPE => KEY_TYPE_UNIQUE,
            COL_LENGTH => 255,
            DB_REQUIRED => true,
            DB_VALIDATION => '/^[a-z0-9_ -.!?]{3,}$/i'
        ],
        'body' => [
            COL_TYPE => COL_TYPE_TEXT,
            DB_REQUIRED => true
        ]
    ];
}
```

- *app/controller/BlogController* This is the part that ties it together..
```
#!php
<?php

namespace App\Controller;

use Dero\Core\BaseController;
use App\Model\BlogModel;

class BlogController extends BaseController
{
    /** @var BlogModel */
    private $oBlogModel;

    public function __construct(BlogModel $oBlogModel)
    {
        $this->oBlogModel = $oBlogModel;
    }

    public function viewPost($id = null)
    {
        $aOpts = [];
        empty($id) ?: $aOpts['id' => $id];

        $oRet = $this->oBlogModel->getPosts($aOpts);
        if ($oRet->HasFailure()) {
            $this->responseStatus(500);
            return ['error' => $oRet->GetError()];
        }
        return $oRet->Get();
    }
}
```

### Create or update the table
Once we've done this we need to table to exist, so we simply open a shell at the root of the project and type:
```
#!bash
./public/cli.php upgrade
```