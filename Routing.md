# How to add server side routes #
* Application routes are to be defined in app/routes/*.php
* Routes are defined with a new entry on the $aRoutes array
* Routes can be defined with a number of keys:
 > * **pattern [required]** - the pattern that the request_uri / cli argument must match
 > * **controller [required]** - the name of the controller to load
 > * **method [required]** - the name of the method to call, or the sub-pattern identifier if matched from the pattern
 > * *dependencies [optional]* - array of classes to inject into the controller's constructor
 > * *args [optional]* - array of sub-pattern identifiers to provide as arguments to the method if matched from the pattern

## Example ##
```
#!php
<?php
$aRoutes[] = [
    'pattern'       => '#^blog/getPosts(/([0-9]+))?/?#i',
    'controller'    => 'App\Controller\BlogController',
    'method'        => 'getPosts',
    'dependencies'  => ['App\Model\BlogModel','Authorize'],
    'args'          => [1]
];
```