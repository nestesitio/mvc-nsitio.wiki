# View Reference for mvc-nsitio
## Extending A Layout
`{@extends 'config:frontend'}`  
When defining a child page, you may use the @extends directive to specify which layout (main template) the child page should "inherit".  
### Alternatives
`{@extends 'config:frontend'}`  when defined a config in config/config.xml:  
`<root>`
    `<themes>`
        `<backend template="layout/sb-admin/main.htm" />`
        `<frontend template="layout/freelancer/main.htm" />`
    `</themes>`
`</root>`  
`{@extends 'layout/freelancer/main.htm'}` if you decide to not define it in config.xml, you have to declare the path to main template file.  
## Include  
@include directive, allows you to easily include another view from within an existing view. All variables that are available to the parent view will be made available to the included view:
`{@include 'freelancer/footer'}`  
## Control Structures
Convenient short-cuts for common PHP control structures, such as conditional statements and loops. These short-cuts provide a very clean, terse way of working with PHP control structures, while also remaining familiar to their PHP counterparts.  
### If Statements
`{if ($a == 5):}`  
`<p>false</p>`  
`{elseif ($a == 3):}`  
`<p>True</p>`  
`{else:}`  
`<p>Else</p>`  
`{endif;}`  
NOTE: Don't nest if statements.

