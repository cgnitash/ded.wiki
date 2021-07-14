The formal grammar of the scripting language is defined below. The grammar only specifies the minimum requirements for the structure of a script, and a specific script might be valid, or not, depending on the particular components and values used.

> *component-type* *variable-name* `=` *component-name* *component-overrides*<sub>opt</sub>

>*component-type* :<br>
> &emsp;__encoding<br>
> &emsp;__process<br>
> &emsp;__substrate<br>
>  &emsp;__population<br>
> &emsp;__converter<br>

> *variable-name* :<br>
>  &emsp; [a-zA-Z][a-zA-Z0-9_]

> *component-name* :<br>
> &emsp; [a-zA-Z][a-zA-Z0-9_]

>*component-overrides* :<br>
> &emsp; `{` *parameter-bind*<sub>opt</sub> *signal-bind*<sub>opt</sub> *tag-bind*<sub>opt</sub> `}` 

> *parameter-bind* :<br>
> &emsp; *parameter-name* `=` *parameter-value*<br>
> &emsp; *parameter-name* `=` `^`*tracked-parameter-value*<br>*
> &emsp; *parameter-name* `=` `!`*variable-name*

> *parameter-value* :<br>
> &emsp; [a-zA-Z0-9_]

> *tracked-parameter-value* :<br>
> &emsp; *variable-name*`-`*parameter-seq*

> *parameter-seq* :<br>
>  &emsp; *parameter-name* `-`*parameter-seq*<br>
>  &emsp; *parameter-name*

> *signal-bind* :<br>
>  &emsp; *signal-name* `->` *signal-converter-seq*

> *signal-converter-seq* :<br>
> &emsp; *converter* `->`*signal-converter-seq*<br>
> &emsp; *signal-name*

> *tag-bind* :<br>
> &emsp; *tag-name* `->` *tag-converter-seq*

> *tag-converter-seq* :<br>
>  &emsp; *converter* `->`*tag-converter-seq*<br>
>  &emsp; *tag-name*
