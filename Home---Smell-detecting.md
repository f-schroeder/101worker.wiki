# Usage

1. Set up 101worker as usual
2. Run our own ```make install-pip-pkgs``` to install extra Python Libraries (xmljson)
3. Java has to be installed and it must be possible to run Java in the console
4. Use ```cd 101worker``` to change directory and run ```python bin/run_module detectSmells``` and ```python bin/run_module smellsPerConrtibution```


# Charactersitics

### detectSmells

The detectSmells module searches for smells in every Java file separately.

It's able to change the styleguide from 'sun' (default) to 'google'.
```bash
styleguide = "sun" #"google"
```

We use the static code analysis tool Checkstyle for checking if Java source code compiles with coding rules.
```bash
command = "java -jar " + dir + os.sep + "checkstyle.jar -c " + dir + os.sep + 
          "checkstyle_checks_" + styleguide + ".xml " + dataPath + " -f xml"
cmdResult = subprocess.check_output(command, shell=True)
```

The input is a xml file for smell configuration
The output is a smell file for each Java source file.
```bash
xml = fromstring(cmdResult)
jsonText = xmljson.badgerfish.data(xml)
jsonText["checkstyle"]["file"]["@name"] = f
jsonText = json.dumps(jsonText)
jsonText = json.loads(jsonText)
```

### smellsPerContribution

This module counts all detected smells for every contribution.

```bash
jsontext = env.get_derived_resource(f, 'smell')
smellCount = len(jsontext['checkstyle']['file']['error'])
data[contribution] += smellCount
```

The output is the smellsPerContribution.json dump file.
