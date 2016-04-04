Contributed by [PhilCowart](https://github.com/PhilCowart) and [JaisonErick](https://github.com/jaisonerick)

Often sending data to the server, along with the file itself, is needed. Using PHP you'll often use the `$_FILES` global to get the file itself and the `$_POST` global to get the other fields values. Here are two examples using ng-file-upload to send files to PHP backend scripts.

## Sending arrays as fields

```js
Upload.upload({
    url: 'api/upload-image.php', 
    method: 'POST',
    file: file,
    sendFieldsAs: 'form',
    fields: {
        tags: [ 'dark', 'moon' ]
    }
})
```

This is the same as the following, using pure HTML form:

```html
<input type="text" name="tags[]" />
<input type="text" name="tags[]" />
<input type="file" name="file" />
```

You can handle the data on the backend like this:

```php
  $filename = $_FILES['file']['name'];
  $tags = $_POST['tags'];  // $tags = array('dark', 'moon');
  $destination = '../assets/img/users/' . $filename;
  move_uploaded_file( $_FILES['file']['tmp_name'] , $destination );
```

## Sending object arrays

Sometimes you need to send multiple objects to the server along with the file itself. Something like this in HTML:

```html
<input type="text" name="contact[0][name]" />
<input type="text" name="contact[0][email]" />
<input type="text" name="contact[1][name]" />
<input type="text" name="contact[1][email]" />
<input type="file" name="file" />
```

Would be like this, using ng-file-upload:

```js
Upload.upload({
    url: 'api/upload-image.php', 
    method: 'POST',
    file: file,
    sendFieldsAs: 'form',
    fields: {
        contact: [
            { name: 'John', email: 'john@example.org' },
            { name: 'Linda', email: 'linda@example.org' }
        ]
    }
})
```

You can handle the data on the backend like this:

```php
  $filename = $_FILES['file']['name'];
  $contacts = $_POST['contact'];
  foreach($contacts as $contact) {
    echo "Name: " + $contact['name'] + "\n";
    echo "E-mail: " + $contact['email'] + "\n";
  }
  $destination = '../assets/img/users/' . $filename;
  move_uploaded_file( $_FILES['file']['tmp_name'] , $destination );
```

