## General

The context of the help has always trailing with 4 spaces and is not depending of the trailing spaces in the source.

##### Example source
```
.SYNOPSIS
Short description
.DESCRIPTION
    Long description
```

##### Result

![Help Example 1](https://github.com/KeesHiemstra/PowerShell/blob/master/Images/HelpExample_01.png)

## .REMARKS

The interpretation of help is different when the .Remarks header found in the help section. .Examples, .Notes, etc. are not visible more.

## Format in .EXAMPLE

### First line

The first line of the example is prefixed with `PS C:\>`. When the first line a greater than `>` character contains, the prefix limited to `PC>` and everything before this is removed.

```
.EXAMPLE
    Get-Foo
    This is result

    Object  Value
    ------  -----
    Result  Value
    Result  Value
    Result  Value
    Result  Value
```

