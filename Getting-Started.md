![](https://drive.google.com/uc?id=1CMBEUf8d_tfhayVv2-bkoo72LirNGQ_S)
This documentation is designed for beginners who want to get started with laravelDash from scratch. It assume that you have prior experience with Laravel framework .
This documentation covers getting up and running with laravelDash. After reading this guide, you will know:
 - How to install and how configure LaravelDash.
 - The general layout of laravelDash.
 - How to customize Routes , Views , Controllers and Events .
 - How to contribute to laravelDash .

# What is LaravelDash ?
Developers are lazy. No, I’m not kidding—they work hard to create systems that help them avoid more work in the future. Especially, repetitive work. And there are quite extreme examples now—we don’t need to write code anymore; it is being generated for us. Laravel Dashboard or LaravelDash provides a powerful user interfaces for CRUD (create, read, update, delete) operations for Laravel applications. It offers additonal features including Charts , Panel Management , Settings , Payment System and Super Simple WYSIWYG ... 

# Installation Via Composer
Before you install LaravelDashboard, you should check to make sure that your system has the proper prerequisites installed. These include: 

- Laravel Framework 5.4+
- Composer
- Laravel Mix
- Node.js & NPM

Laravel dashboard is super easy to install. After creating your new Laravel application you can include the Voyager package with the following command:

<pre>
composer require yal/laraveldash
</pre>

# Configuration
Firstly, make sure to create a new database and add your database credentials to your .env file :

<pre>
APP_URL=http://localhost
DB_HOST=localhost
DB_DATABASE=homestead
DB_USERNAME=homestead
DB_PASSWORD=secret
</pre>

Laravel dashboard will automatically register its service provider if you are using Laravel >=5.5. If you are using Laravel dashboard with Laravel 5.3 or 5.4, add Laravel dashboard's service provider in your application's config/app.php file:

<pre>
    /*
    |--------------------------------------------------------------------------
    | Autoloaded Service Providers
    |--------------------------------------------------------------------------
    |
    | The service providers listed here will be automatically loaded on the
    | request to your application. Feel free to add your own services to
    | this array to grant expanded functionality to your applications.
    |
    */

    'providers' => [

        /*
         * Laravel Framework Service Providers...
         */
        Illuminate\Auth\AuthServiceProvider::class,
        Illuminate\Broadcasting\BroadcastServiceProvider::class,
        Illuminate\Bus\BusServiceProvider::class,
        Illuminate\Cache\CacheServiceProvider::class,
        Illuminate\Foundation\Providers\ConsoleSupportServiceProvider::class,
        Illuminate\Cookie\CookieServiceProvider::class,
        Illuminate\Database\DatabaseServiceProvider::class,
        Illuminate\Encryption\EncryptionServiceProvider::class,
        Illuminate\Filesystem\FilesystemServiceProvider::class,
        Illuminate\Foundation\Providers\FoundationServiceProvider::class,
        Illuminate\Hashing\HashServiceProvider::class,
        Illuminate\Mail\MailServiceProvider::class,
        Illuminate\Notifications\NotificationServiceProvider::class,
        Illuminate\Pagination\PaginationServiceProvider::class,
        Illuminate\Pipeline\PipelineServiceProvider::class,
        Illuminate\Queue\QueueServiceProvider::class,
        Illuminate\Redis\RedisServiceProvider::class,
        Illuminate\Auth\Passwords\PasswordResetServiceProvider::class,
        Illuminate\Session\SessionServiceProvider::class,
        Illuminate\Translation\TranslationServiceProvider::class,
        Illuminate\Validation\ValidationServiceProvider::class,
        Illuminate\View\ViewServiceProvider::class,
        /*
         * Package Service Providers...
         */

        /*
         * Application Service Providers...
         */
        App\Providers\AppServiceProvider::class,
        App\Providers\AuthServiceProvider::class,
        App\Providers\BroadcastServiceProvider::class,
        App\Providers\EventServiceProvider::class,
        App\Providers\RouteServiceProvider::class,

        /*
         * Laravel dashboard Service Provider
         */
        \Yasser\LaravelDashboard\DashboardServiceProvider::class,

    ],
      
    
</pre>

Next, you need to publish the laravel dashboard configuration file:

<pre>
 php artisan vendor:publish --provider="\Yasser\LaravelDashboard\DashboardServiceProvider" --tag="config"
</pre>

This is the default content of the config file that will be published as config/laravelDash.php:

<pre>
<?php


  return [

      /*
     |--------------------------------------------------------------------------
     | Application Name
     |--------------------------------------------------------------------------
     |
     | This value is the name of your application. This value is used when the
     | framework needs to place the application's name in a notification or
     | any other location as required by the application or its packages.
     |
     */

      'name' => 'Laravel Dashboard',

      /*
      |------------------------------------------------------------------------------
      | Prefix
      |------------------------------------------------------------------------------
      |
      | The prefix method may be used to prefix each route in the group with a given URI
      | By Default Laravel Dashboard use library as prefix for all routes
      |
      |
      */

      'prefix' => 'library',

      /*
      |------------------------------------------------------------------------------
      | Route
      |------------------------------------------------------------------------------
      |
      | Here you can customize the name of all routes provided by Laravel Dashboard
      |
      */

      'routes' => [

          'Dashboard', 'Settings', 'Manage', 'JsonManage' , 'Users' , 'Checkout' , 'Store'

      ],

      /*
      |------------------------------------------------------------------------------
      | Middleware
      |------------------------------------------------------------------------------
      |
      | Here you can add your own custom middleware.
      |
      */


      'middleware' => [

         'auth','web'

      ],



      /*
      |------------------------------------------------------------------------------
      | Views
      |------------------------------------------------------------------------------
      |
      | Here you can Modify all your views . By Default Laravel Dashboard
      | Modify just Dashboard view ,
      |
      */

      'views' => [

          'Post' => [

              'intro_post' => 'A place to publish your best work !',

              'desc_post' => 'A place where words matter. LaravelDash taps into the brains of the world\'s most insightful writers and thinkers.'

          ],

          'Store' => [

               'intro_store' => 'Easy Online Shopping‎ !',

               'desc_store' => 'Online shopping for the latest electronics, fashion, phone accessories, computer electronics, toys, home&garden, home appliances, tools, home improvement ...'

          ],

          'Dashboard' => [

              'intro_paragraph' => 'Build Laravel Web Applications faster than ever , Easy to install , Effortless to customize.',

              'intro_button' => 'Learn about what I do',

              'button_link' => '',

              'stuff' => [

                  'title' => "Here's all the stuff I do.",

                  'sub_title' => 'Revolutionize how you build the web.',

                  'first_stuff' => [

                       'icon' => 'icon featured fa fa-diamond',

                       'title' => 'Modern UI',

                       'content' => 'Laravel Dashboard provides a modern, responsive interface that you can be proud to put in front of your users.'

                  ],

                  'second_stuff' => [

                      'icon' => 'icon featured fa-flash',

                      'title' => 'Ridiculously fast',

                      'content' => 'Laravel Dashboard was designed to help developers take applications from concept to completion as quickly as possible.'

                  ],

                  'third_stuff' => [

                      'icon' => 'icon featured fa fa-book',

                      'title' => 'Easy to work with',

                      'content' => 'We have provided detailed documentation as well as specific code examples to help new users get started.'

                  ]

              ]

          ]

      ]

  ];


</pre>

# Migration
Generated migrations are regular Laravel migrations , Run the migrations with:

<pre>
php artisan migrate
</pre>

# Defining Relationships
Database tables are often related to one another. For example, a blog post may have many comments, or an order could be related to the user who placed it. Eloquent makes managing and working with these relationships easy. so go to App\User.php and add UserRelation

<pre>
   <?php

namespace App;

use Illuminate\Notifications\Notifiable;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Yasser\LaravelDashboard\Traits\UserRelation;

class User extends Authenticatable
{
    use Notifiable,UserRelation;

}
    
</pre>

# Defining Resources
By default, Laravel dashboard resources are stored in the resources directory of your application. You may generate a new resource using the dashboard:resource Artisan command:

<pre>
php artisan LaravelDash:resource {name}
</pre>

# How Can I Help?
Anybody can help by doing any of the following:

- Help us write and maintain the content on this site (see the writer's guide).
- Contribute to the core repository.
- Ask your employer to use Laravel dashboard in projects.
- Make a tutorial that you explain Laravel dashboard.
- Follow our Laravel dashboad repository.

# Bug Report
If you've found a problem in Laravel dashboard which is not a security risk, do a search on GitHub under Issues in case it has already been reported. If you are unable to find any open GitHub issues addressing the problem you found, your next step will be to open a new one. (See the next section for reporting security issues.) your issue should contain a title and a clear description of the issue. You should also include as much relevant information as possible and a code sample that demonstrates the issue. The goal of a bug report is to make it easy for yourself - and others - to replicate the bug and develop a fix. Remember, bug reports are created in the hope that others with the same problem will be able to collaborate with you on solving it. Do not expect that the bug report will automatically see any activity or that others will jump to fix it. Creating a bug report serves to help yourself and others start on the path of fixing the problem.