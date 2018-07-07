## Configure the dependencies

The dependencies of a plug-in project should be managed through the use of a [target platform](http://www.vogella.com/tutorials/EclipseTargetPlatform/article.html). The archetype automatically generates an empty one called:

- `releng/<artifactId>.releng.targetplatform/<artifactId>.releng.targetplatform.target`.

Since Tycho uses this target platform to configure Maven build, you should update this file each time your project requires a new dependency.