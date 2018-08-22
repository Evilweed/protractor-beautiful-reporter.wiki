If you decorate your describes or its texts in the style of https://www.npmjs.com/package/karma-jasmine-spec-tags
e.g. `it('file upload timemout check #slow', function() { expect(0).toEqual(1); });`
_"#slow" is tag in this example _
And if you want to process them in the following report of protractor-beautiful-reporter, you need to implement two steps:
- Parse the tags into meaningful metadata 
- Show and present them in html page

I will describe step 1) here and give a hint how to achieve step 2)

Step 1 include this code snippet in your protractor.conf and adapt it to your needs:
```javascript
jasmine.getEnv().addReporter(
      new HtmlReporter({
        baseDirectory: e2eOutputDir
        , preserveDirectory: false
        // , cssOverrideFile: "assets/reporter-style.css",
        ,gatherBrowserLogs: true,
        jasmine2MetaDataBuilder: function (spec, descriptions, results, capabilities) {
          let metaData=originalJasmine2MetaDataBuilder(spec, descriptions, results, capabilities);
          metaData.tags=[];
          if(descriptions && descriptions.length >0) {
            for(let i=0;i<descriptions.length;i++) {
              //the prefix # can be changed to your desired tag pattern ...tags are limited to alphanumeric characters and underscore
              const tagRgx=/#([a-zA-Z0-9_]+)/g;
              var match;
              while(match=tagRgx.exec(descriptions[i])){
                if(match.length>1) {
                  metaData.tags.push(match[1]);
                }
              }
              //filter out tags from the standard view
              descriptions[i]=descriptions[i].replace(/#[a-zA-Z0-9]+/g,'');
            }
          }
          //call the original method after my own mods
          return metaData;
        }
      }).getJasmine2Reporter()
    );
```

You have to change # in the tagRgx if you want to use another tag prefix (see karma-jasmine-spec-tags for inspiration)

The above codesnippet achieves that your combined.json and all single result .json files in your e2e output folder will contain an extra property tags:[] which contains all tags from you describes and its.
e.g. a single json result file (I) it might look like this
