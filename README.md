<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework. You can also check out [Laravel Learn](https://laravel.com/learn), where you will be guided through building a modern Laravel application.

If you don't feel like reading, [Laracasts](https://laracasts.com) can help. Laracasts contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

## Laravel Sponsors

We would like to extend our thanks to the following sponsors for funding Laravel development. If you are interested in becoming a sponsor, please visit the [Laravel Partners program](https://partners.laravel.com).

### Premium Partners

- **[Vehikl](https://vehikl.com)**
- **[Tighten Co.](https://tighten.co)**
- **[Kirschbaum Development Group](https://kirschbaumdevelopment.com)**
- **[64 Robots](https://64robots.com)**
- **[Curotec](https://www.curotec.com/services/technologies/laravel)**
- **[DevSquad](https://devsquad.com/hire-laravel-developers)**
- **[Redberry](https://redberry.international/laravel-development)**
- **[Active Logic](https://activelogic.com)**

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).


//作業

a.wisd_quickstart 專案定義了哪些命名空間(name space)，命名空間的基底目錄各為何？

|      Name space        |基底目錄|
| ---------              |-------            |
|  App\                  | app\              | 
| Database\\Factories    |database\\factories|
|Database\\Seeders       |database\\seeders  |
|Tests\                  |tests\             |


***

b.wisd_quickstart 專案預定安裝那些必需(require)的套件& 版本，以及專案開發過程必需(require-dev)的套件&版本。

require 套件與版本
1.php 8.2 以上
2.fruitcake/laravel-cors 2.0以上
3.guzzlehttp/guzzle 7.0.1以上
4.laravel/framework 8.1以上
5.laravel/sanctum  2.11以上
6.laravel/tinker  2.5以上
******************
require-dev 套件與版本
1.facade/ignition 2.5以上
2.fakerphp/faker  2.0以上
3.laravel/sail  1.0以上
4.mockery/mockery 1.42以上
5.nunomaduro/collision 5.0以上
6.phpunit/phpunit 9.3以上
*******************


c.請分別找出上述兩個套件的開發者、原始碼或網站的URL、以及各自相依那些套件，請試著找出兩三個這些相依套件在專案當中的位置，以及在composer.lock檔案當中packages區域的位置&套件資訊。
1.fruitcake/laravel-cors
● 開發者 / 維護者
    主要作者為 Barry vd. Heuvel
● 原始碼與套件頁 URL
    原始碼（GitHub）：https://github.com/fruitcake/laravel-cors
● 主要相依套件
    illuminate/support
● 在專案中的實際位置
    vendor/fruitcake/laravel-cors/
● 在 composer.lock 中的 packages 區
*************************************

2.guzzlehttp/guzzle
● 開發者 / 維護者
    Guzzle 目前由 Nyholm、Graham Campbell 等人共同維護
● 原始碼與網站 URL
    原始碼（GitHub）:https://github.com/guzzle/guzzle
● 主要相依套件
    php
● 在專案中的實際位置
    vendor/guzzlehttp/psr7/
● 在 composer.lock 中的 packages 區
**********************************

d.請分別找出laravel/framework及 guzzlehttp/guzzle 兩個套件定義了哪些命名空間(name space)，命名空間的基底目錄各為何？

1.laravel/framework 的命名空間
● 主要命名空間
    Illuminate\
● 基底目錄  
    位於 src/Illuminate/ 目錄
********************************

2.guzzlehttp/guzzle 
● 主要命名空間
    GuzzleHttp\
● 基底目錄
    位於 src/ 目錄
**********************************

e.請開啟專案當中的 Controller 類別，位於/app/HTTP/Controllers/Controller.php，請說出此類別在怎樣的 namespace。

1.namespace App\Http\Controllers
*************************************

f.述 Controller 類別使用(use)了哪些其他類別，你可以找出這些類別在那個套件、以及它們的程式碼嗎？

1.Illuminate\Routing\Controller
位置在:vendor/laravel/framework/src/Illuminate/Routing/Controller.php

2.Illuminate\Foundation\Bus\DispatchesJobs
位置在:vendor/laravel/framework/src/Illuminate/Foundation/Validation/ ValidatesRequests.php
***************************************************************************
