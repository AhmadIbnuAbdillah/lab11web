# lab11web
ahmad ibnu abdillah <br>
ti.24.a.5
# kode
```
<?php
include "config.php";
include "class/database.php";
include "class/form.php";

session_start();

// Mengambil path dari URL
$path = isset($_SERVER['PATH_INFO']) ? $_SERVER['PATH_INFO'] : '/home/index';
$segments = explode('/', trim($path, '/'));

// Menentukan Module dan Halaman
$mod = isset($segments[0]) ? $segments[0] : 'home';
$page = isset($segments[1]) ? $segments[1] : 'index';

$file = "module/{$mod}/{$page}.php";

include "template/header.php";

if (file_exists($file)) {
    include $file;
} else {
    echo "<div>Modul tidak ditemukan: $mod/$page</div>";
}

include "template/footer.php";
?>
```
![img](https://github.com/AhmadIbnuAbdillah/img11/blob/8446c51cf9569736d90ba52b07b60511f07d9213/Screenshot%202026-01-06%20205934.png)
![img](https://github.com/AhmadIbnuAbdillah/img11/blob/8446c51cf9569736d90ba52b07b60511f07d9213/Screenshot%202026-01-06%20205920.png)
