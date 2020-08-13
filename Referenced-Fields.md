# Referenced Values

You can reference a value instead of set a static value.

This value will be passed when the steps are assigned **not** on creation.

The notation for secrets is to start $ i.e. $masterPassword

**note:** If there is a space infront of the $ or any other characters it will be treated as such

References are not case sensitive but don't allow for spaces. 

If you want to pass a value with $ you can use /$ which will be parsed as $

At step submission, referenced fields will be checked to exist.

## Managing Referenced Values

Referenced fields cannot be deleted, only the values can be changed or the referenced field is disabled.
