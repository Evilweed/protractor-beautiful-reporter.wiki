Your can use the `cssOverrideFile` option of the HtmlReporter to include your custom css file.
But when you do that report looks broken. The reason is: If you use the cssOverrideFile option your file "replaces" the bootstrap.css in the report.

To reinclude bootstrap.css your css file could look like this:
```css
@import url("bootstrap.css");

h2 {
  font-family: "Consolas";
}

```
When you import the "bootstrap.css" at the top of your custom css file both your custom css file and the needed bootstrap.css is included.

Note: Still you would see no results in the actual report because you have to copy your custom css file to the e2e output directory. Look at [Extra-content-in-output-folder][Arbitrary case-insensitive reference text]how to do that.

[Extra content in output folder](Extra-content-in-output-folder)