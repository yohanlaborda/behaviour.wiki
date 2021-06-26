### Manual

You need to add the extension.neon in your PHPStan file settings.

```neon
includes:
    - vendor/yohanlaborda/behaviour/extension.neon
```

### Parameters

The rule can be configured with various parameters.

```neon
parameters:
    behaviour:
        expressions: ["/^.+(Service)$/", "/^.+(Stage)$/"]
        extensions: ["feature", "features"]
        maximumIfAllowed: 3
        maximumLinesInMethod: 10
        maximumLinesInClass: 100
```

### Expressions

You can use the regular expression you want to parse the files. By default the files ending in Name**Service**.php and Name**Stage**.php are searched.

```neon
parameters:
    behaviour:
        expressions: ["/^.+(Service)$/", "/^.+(Stage)$/"]
```

### Extensions

To change the extension you must configure the extensions parameter, indicating the desired extensions.

```neon
parameters:
    behaviour:
        extensions: ["feature", "features"]
```

### Maximum if allowed

Number of ifs allowed in a method of a class.

```neon
parameters:
    behaviour:
        maximumIfAllowed: 3
```

### Maximum lines in method

Indicates the number of lines allowed in a method of a class.

```neon
parameters:
    behaviour:
        maximumLinesInMethod: 10
```

### Maximum lines in class

Indicates the number of lines allowed in a class.

```neon
parameters:
    behaviour:
        maximumLinesInClass: 100
```