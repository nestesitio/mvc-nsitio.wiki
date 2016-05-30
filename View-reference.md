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
