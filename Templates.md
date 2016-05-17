# What to call
Use TemplateEngine::LoadView(string view[, array vars]) to load a view file, and optionally pass an array of values to be replaced into the template. The key to the engine is using braces {}, however in an effort to work well with angular, we do not match double braces {{}}.

## Configuration
* website > template > extensions - array(string) - array of possible extensions for view files
* website > template > paths - array(string) - array of paths from ROOT where view files may exist

## Syntax possibilities
- {each|array>name}...{/each} array must be a key in the vars argument, and name can be referenced within the repeated section 
```
#!html
{each|styles>style}
  <link rel="stylesheet" type="text/css" href="{style}" />
{/each}
```
- {class::method(args)} Call a static method with specified args. As a hack, use static for the class name and the name of any global function for the method to call it. Note that string args are unquoted. 
```
#!html
{ResourceManager>AddStyle(site)}
{static>date(Y)}
{static>time()}
```
- {keyword} replaced with a constant, or value passed in the vars array.
```
#!html
{PHP_INT_MAX}
{DIRECTORY_SEPARATOR}
```
- {tpl|name} call another template in place with the given name
```
#!html
{tpl|header}
  <p> some content </p>
{tpl|footer}
```
- {global array|key} access a value from a global, supports _SERVER, _POST, _GET
```
#!html
<input type="text"
       name="username"
       value="{_POST|username}" />
```
- {class|method} Attempt to instantiate a class and call the given method on the resulting object
- {variable|default} Try to use a variable passed in, if not given use the default value instead