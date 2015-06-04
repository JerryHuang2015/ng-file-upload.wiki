Contributed by [PhilCowart](https://github.com/PhilCowart)
```js
Upload.upload({
    url: 'api/upload-image.php', 
    method: 'POST',
    file: file, 
})
```

```php
  $filename = $_FILES['file']['name'];
  $destination = '../assets/img/users/' . $filename;
  move_uploaded_file( $_FILES['file']['tmp_name'] , $destination );
```