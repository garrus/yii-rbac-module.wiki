# yii-rbac-module
This repository is based on the yii extension [[Yii 1.1: srbac|http://www.yiiframework.com/extension/srbac]].
Thanks to the effort of the author.

## Features
 * Auto scanning and building of auth items, based on controller/action structure. (by the original extension)
 * Using bootstrap v3 theme. Looking good.
 * Auto creation of user table and superadmin on first visit.
 * Dynamic password validation on log in.

## Changelog
https://github.com/garrus/yii-rbac-module/wiki/Changelog

## Requirements
This module requires PHP >= 5.4 and Yii >= 1.13.

## Setup
 1. Create a folder named "srbac" under the module folders of your project (e.g. protected/modules/srbac). Release all the files of this repository under it. (Of course you can do it another way by setting a sub module in your CSV if you are also using git like us, and would like to keep up with any future updates.)
 2. Config `Yii::app()->user->loginUrl` to be `srbac/user/login`.
 3. Config `Yii::app()->authManager` to use class `application.modules.srbac.components.SDbAuthManager`.
 4. Add "srbac" under "modules" in your config/main.php, and here are the options of the module:
    * **adminEmail** _required_. The email address of admin.
    * **enableDynamicLoginPass** _optional_. You can consider to set it to false if you don't need a dynamic password authentication on login, or when there is no available email ftp service. Defaults to true.
    * **mailer** _required_ when **enableDynamicLoginPass** is true. We are using a component [[Yii-MultiMailer|https://github.com/bizley-code/Yii-MultiMailer]] to do mail sending, so you need to configure it accordingly. If you are also using it in your project, you can simply specify the component id here. 
    * **backendHomeUrl** _required_. The home page url of your project's back-end, where a user will be redirected to after login. However, admin user will always be redirected to user list.
    * **userIdentityClass** _optional_. You can specify the class of UserIdentity when used on login. Make sure that it extends `application.modules.srbac.components.SrbacUserIdentity`. (Normally you can override method `getPersistedStates()` to export anything into session on your need. The user object is available by method `getUser()`)
    * **notAuthorizedView** _optional_. The view to be rendered when an access attempt is denied on auth check. Defaults to `srbac.views.authitem.unauthorized`.
    * **allowRegister** _optional_. Whether user self-registration is allowed. Defaults to false.
    * **scanExclude** _optional_. Specify a path alias to a php file, which returns a list of path aliases, which will be excluded during scanning for auto creation of auth items. This option allows you to prevent irrelevant controllers to be included. The aliases listed in the file can refer to a directory or a file. (e.g. `application.controllers.M.Operation`, `application.controllers.TestController`.) If the path aliases can not be parsed by `Yii::getPathOfAlias()`, an `E_USER_WARNING` will be triggered.
    * **authCookieDuration** _optional_. Seconds before yii auth cookie expires. (Auth cookie is set on login, which allows you to login without validate credential after your browser is closed and reopened.) This option defaults to 3600, and any value that is not a positive integer will be ignored (without warning) and no cookie will be set for this session. Note: This option only works when `Yii::app()->user->allowAutoLogin` is true. 

    Now the config file looks like this:
        
        
        'modules' => [
            'srbac' => [
                'adminEmail' => '', // MUST
                //'enableDynamicLoginPass' => true, // defaults to true,
                'mailer' => [
                    // if you'd like to use your own version of MultiMailer, override the "class" attribute
                    // 'class' => 'path.to.your.own.MultiMailer',
                    'setFromAddress' => 'info@website.com',
                    'setFromName' => 'My Application',
                    'setMethod' => 'SMTP',
                    'setOptions' => [
                        'Host' => '', // the host address of SMTP service
                        'Port' => 9898, // port
                        'SMTPAuth' => true,
                        'Username' => 'username',
                        'Password' => 'password',
                    ],
                ]
                /* Or if you are also using the Yii-MultiMailer component, an component id is all that needed: */
                // 'mailer' => 'myMailer',

                'backendHomeUrl' => '/admin/home',

                // 'userIdentityClass' => '', // defaults to SrbacUserIdentity
                // 'notAuthorizedView' => 'srbac.views.authitem.unauthorized',
                // 'allowRegister' => true, // defaults to false
                // 'scanExclude' => 'application.data.srbacScanExclude', // defaults to null
                // 'authCookieDuration' => 3600, // seconds. defaults to 3600
            ],
        ],

        'components' => [
            'user' => [
                'loginUrl' => ['srbac/user/login'],
            ],
            'authManager' => [
                'class' => 'application.modules.srbac.components.SDbAuthManager',
                'connectionID' => 'db', // the id of a db connection

                // These three table should already exists, and the schemas should follow these *.sql under
                // yii-framework/web/auth/*.sql. 
                // However you can open /srbac/default/createAuthTables in your browser to auto generate the
                // tables in your development environment.
                'itemTable' => item_table_name,
                'itemChildTable' => item_child_table_name,
                'assignmentTable' => assignment_table_name,
            ],
        ],
 5. For each of the controllers that you want to be managed by RBAC, it should extend `application.modules.srbac.controllers.SBaseController`. You can import it on the top of your controller class like this:

        <?php 
        Yii::import('application.modules.srbac.controllers.SBaseController', true);
        class MyBizController extends SBaseController {
             ...
        }
  Actually you may not have to modify every controller files. Instead, you only need to modify your original base controller. But if you only want some of your controllers to be protected by RBAC, normally you have two ways to do that: 
    1. modify those controllers one by one.
    2. create another base controller (that extends `SBaseController`) as those controllers' parent class.
 6. By default, all actions requires a login user to visit. In case you want some actions to be accessible to guest users, write the action id in the property `$guestAccessible` of your controller:

        class MyBizController extends SBaseController {
            public $guestAccessible = ['contact', 'about'];

            // these two actions are now accessible to guest
            public function actionContact(){ ... }
            public function actionAbout(){ ... }
        }
 7. Every successful access is logged under category `srbac.access.*`, where * is the request method (e.g. get, post). By setting up a log route (e.g. [[CDbLogRoute|http://www.yiiframework.com/doc/api/1.1/CDbLogRoute]]) with [[CLogFilter|http://www.yiiframework.com/doc/api/1.1/CLogFilter]], you can log every user activities with enough details:

        'components' => [
            'log' => [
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
            ]
        ],

## Usage
 * To begin, point your browser to _/srbac/user/login_, and the admin account is created automatically. The login name, email address and randomly generated password will be displayed for your information (only once!). You are strongly suggested to changed the password immediately.
 * 

## Notes
 * on unauthorized (TBD)

## Troubleshooting
 * (TBD)