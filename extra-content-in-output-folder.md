# Copying additional content to the e2e output folder
The are valid reasons for putting extra files into the output folder (the folder where the reporter result files are copied).

Edit your protractor.conf and put some extra "requires" on top

```javascript
const fs = require("fs");
const path = require("path");

```

