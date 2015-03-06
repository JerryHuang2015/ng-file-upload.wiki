Contributed by [PhilCowart](https://github.com/PhilCowart)
```js
$upload.upload({
    url: 'api/upload-image.php', 
    headers: {'Content-Type': file.type},
    method: 'POST',
    data: file,
    file: file, 
})
```

```php
  $filename = $_FILES['file']['name'];
  $destination = '../assets/img/users/' . $filename;
  move_uploaded_file( $_FILES['file']['tmp_name'] , $destination );
```