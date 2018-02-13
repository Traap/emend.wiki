### Definition
The definition of _emend_ is to "make corrections and improvements," in that context **emend** is a **RubyGem** that reads **YAML** files as input, and process the inputs to 1) clone repositories, 2) create symbolic links, and install programs.

### Strict conventions
**emend** knows how to install applications (apps) and bundles.  [emend-computer](https://github.com/Traap/emend-computer) has several apps and bundles preconfigured.  **emend** follows strict file name placement and file name conventions as follows:

```bash
path/to/your/project/app/gradle/gradle.yaml
path/to/your/project/app/openjdk-8-jdk/openjdk-8-jdk.yaml
path/to/your/project/bundle/my-computer/mycomputer.yaml
```
### Examples
To install grade with emend the following command is used:
```bash
emend --nodryrun --verbose --app=gradle
```
To install my-computer bundle with emend the following command is used:
```bash
emend --nodrurun --verbose --bundle=my-computer
```

### Add newcomponnet() to bashrc
I recommend adding the following function to bashrc.
```bash
function newcomponent() {
  ${HOME}/git/emend/bin/newcomponent
}
```

### Initialize a new app or a new bundle with component function.

```bash
newcomponent

Usage: newcoponent [OPTIONS]
Run newcomponent to create a new emend application folder and file.

OPTIONS
  --app     Application name to create.

  --bundle  Bundle name to create.

  --help    Display this message.
```


