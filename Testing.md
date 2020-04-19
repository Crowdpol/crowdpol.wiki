Used [Mocha](https://mochajs.org/)

Meteor packaged used for Mocha testing:
[practicalmeteor:mocha](https://github.com/practicalmeteor/meteor-mocha)

Has since depreciated, needs to be updated to:
[meteor-mocha](https://github.com/meteortesting/meteor-mocha)

Tests are conducted at an API level to test CRUD functions and methods at server level.
They can be found in the following folders:
- Root (crowdpol)
 -api
  -[schema name] i.e. Folder named "comment"
   - [schema_name].js (This will be the DB schema)
   - [schema_name].tests.js (This is the mocha test file) 
   - methods.js (This is where your Meteor method code reside. These can be called from the client)
   - methods.tests.js
meteor-mocha


To run tests on port 8000:

'yarn test'

or alternatively:

'meteor test --driver-package practicalmeteor:mocha --port 8000'

Code Libaries used


