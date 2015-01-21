# yii-rbac-module
This repository is based on the yii extension [[Yii 1.1: srbac|http://www.yiiframework.com/extension/srbac]].
Thanks to the effort of the author.

## Features
 * Auto scanning and building of auth items, based on controller/action structure. (by the original extension)
 * Using bootstrap v3 theme. Looking good.
 * Auto creation of user table and superadmin on first visit.
 * Easier to setup.

## Requirements
This module requires PHP >= 5.4 and Yii >= 1.14.

## Setup
 1. Create a folder named "srbac" under the module folders of your project (e.g. protected/modules/srbac). Release all the files of this repository under it. (Of course you can do it another way by setting a sub module in your CSV if you are also using git like us, and would like to keep up with any future updates.)
 2. Add "srbac" under "modules" in your config/main.php to let Yii know this module.
 3. Modify the "loginUrl" of the component "user" to be "srbac/user/login". (yes, still in config/main.php).
 4. Setup the component "authManager" to use "application.modules.srbac.components.SDbAuthManager":

        'modules' => [
            'srbac',
        ],

        'components' => [
            'user' => [
                'loginUrl' => ['srbac/user/login'],
            ],
            'authManager' => [
                'class' => 'application.modules.srbac.components.SDbAuthManager',
                'db' => 'db', // the id of a db connection

                // These three table should already exists, and the schemas should follow these *.sql under
                // yii-framework/web/auth/*.sql. 
                // However you can open /srbac/default/createAuthTables in your browser to auto generate the
                // tables in your development environment.
                'itemTable' => item_table_name,
                'itemChildTable' => item_child_table_name,
                'assignmentTable' => assignment_table_name,
            ],
        ],
 5. For each of the controllers that you want to be managed by RBAC, it should extend _SBaseController_. You can import it on the top of your controller class like this:

        <?php 
        Yii::import('application.modules.srbac.controller.SBaseController', true);
        class MyBizController extends SBaseController {
             ...
        }
  Actually you may not have to modify every controller files. Instead, you only need to modify your original base controller. But if you only want some of your controllers to be protected by RBAC, normally you have two ways to do that: 
    1. modify those controllers one by one.
    2. create another base controller (that extends _SBaseController_) as those controllers' parent class.
 6. By default, all actions requires a login user to visit. In case you want some actions to be accessible to guest users, write the action id in the property _$guestAvailable_ of your controller:

        class MyBizController extends SBaseController {
            public $guestAccessible = ['contact', 'about'];

            // these two actions are now accessible to guest
            public function actionContact(){ ... }
            public function actionAbout(){ ... }
        }
 7. Every successful access is logged under category srbac.access.*, where * is the request method (e.g. get, post). By setting up a log route (e.g. [[CDbLogRoute|http://www.yiiframework.com/doc/api/1.1/CDbLogRoute]]) with [[CLogFilter|http://www.yiiframework.com/doc/api/1.1/CLogFilter]], you can log every user activities with enough details:

        'components' => [
            'class' => 'CLogRouter',
            'routes' => [
                [
                    'class' => 'CDbLogRoute',
                    'categories' => 'srbac.access.*',
                    'connectionID' => 'db', // if omitted, a SQLite database will be auto created and used
                    'filter' => [
                        'class' => 'CLogFilter',
                        'prefixSession' => true,
                        'prefixUser' => true,
                        'logVars' => ['_GET', '_POST', '_FILES', '_SESSION'],
                    ],
                ]
            ]
        ],

## Usage
 * To begin, point your browser to /srbac/user/login. You'll see the super admin account is created automatically.
 * (TBD)

## Notes
 * on unauthorized (TBD)

## Troubleshooting
 * (TBD)