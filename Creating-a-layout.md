1. Create a file under [_layouts](https://github.com/css566/css566.github.io/tree/master/_layouts)
2. Give it a descriptive name, (don't use names like `template`, `mytemplate` and so on) be sure the name doesn't contain `spaces`, `-` or other special characters. Using lowercase with underscores to separate words is recommended. Eg `useful_template_name.html`
3. A layout consists of two parts, the `HTML` which defines the structure of the page and the `content` which is written for each post / unit.
4. Here's a simple layout 

```html
<!DOCTYPE html>
<html>
<head>
    <title>{{ site.title }}</title>
</head>
<body>
    <h1>This is using a sample layout</h1>
    <h2>The content created on {{ site.time | date_to_string }} goes below</h2>
    <div class="content">
        {{ content }}
    </div>
</body>
</html>
```

5. Notice the special markup enclosed in `{{ }}` defines dynamic information that is generated for each page.