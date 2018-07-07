## Use the remote archetype

As any other archetype, the Tycho Archetype can be used from the command line. It is identified by the following properties:

| Property | Value |
| :---         |     :---:      |  
| Group ID | `fr.kazejiyu.maven.archetypes` |  
| Artifact ID | `kazejiyu-tycho-archetype` |  
| Version | (see Bintray badge above) |  

Type the following command to use the archetype and to start the generation of a new project:
```
mvn archetype:generate -DarchetypeGroupId=fr.kazejiyu.maven.archetypes -DarchetypeArtifactId=kazejiyu-tycho-archetype -DarchetypeRepository=https://dl.bintray.com/kazejiyu/maven
```

## Use a local installation of the archetype

You can alternatively install the archetype locally in order to use it at any time, even without any Internet connection.

To this end, you have to:

1. Clone this repository
```
git clone https://github.com/KazeJiyu/kazejiyu-tycho-archetype.git
```

2. Install the archetype
```
cd kazejiyu-tycho-archetype
mvn install
```

3. Use the archetype
```
mvn archetype:generate -DarchetypeGroupId=fr.kazejiyu.maven.archetypes -DarchetypeArtifactId=kazejiyu-tycho-archetype -DarchetypeCatalog=local
```