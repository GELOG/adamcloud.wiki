# Current setup
![image hierarchy](http://yuml.me/diagram/plain;dir:LR/class/[SNAP:1.0beta15]-^[Ubuntu:14.04.1], [ADAM:0.14]-^[Spark:1.1-bin-hadoop2.3], [ADAM:0.15]-^[Spark:1.2-bin-hadoop2.3], [Avocado:0.0-master-branch-s1.1-h2.3]-^[Spark:1.1-bin-hadoop2.3], [Avocado:0.0-master-branch-s1.2-h2.3]-^[Spark:1.2-bin-hadoop2.3], [Spark:1.1-bin-hadoop2.3]-^[Java:openjdk7], [Spark:1.1-bin-hadoop2.4]-^[Java:openjdk7], [Spark:1.2-bin-hadoop2.3]-^[Java:openjdk7], [Java:openjdk7]-^[Ubuntu:14.04.1], [Hadoop:2.3]-^[Java:openjdk7], [Hadoop:2.6]-^[Java:openjdk7], [Spark:1.1-bin-hadoop2.3]->[Hadoop:2.3], [Spark:1.2-bin-hadoop2.3]->[Hadoop:2.3])

# Docker-releated Issues

## Repeateability
Some images are building from source (e.g. avocado builds from GitHub sources). This means that when we want to update the Dockerfile for an already published image on the Docker Hub, the resulting code may have changed beyond our control. This can cause unexpected behavior to the users of the image, and can perhaps even break user's pipeline.

Therefore, we established a set of rules below to provide **_better_** repeatability.

(_As for configuration management systems, it would be really difficult to reach 100% repeatability guarantee, but good-enough guarantee seems acceptable._)

### Rules

1. All images MUST be **versioned using the encapsulated technology's version** (the image for Hadoop 2.6.1 would be named `hadoop:2.6.1`.
2. **[Semantic Versioning](http://semver.org/) is assumed** unless otherwise specified (e.g. the version number follows the `MAJOR.MINOR.PATCH` convention, where breaking changes are only allowed in `MAJOR` increment).
3. Images with **complete version number (e.g. `2.6.1`) SHOULD NEVER change** once published to the Docker Hub.
4. Only **image aliases (e.g. `2.6`, `2`) are allowed to change**. At first `hadoop:2`, `hadoop:2.6`, and `hadoop:2.6.1` may all point to the same image. When the image `hadoop:2.6.2` is released, the images `hadoop:2` and `hadoop:2.6` are updated.
4. 
locked dependencies

release frequency

5. ubuntu for now
5. Java, openjdk for now
6. official images
7. image size

Users should use the full version

how to manage dependency

# Future evolution
![image hierarchy](http://yuml.me/diagram/plain;dir:LR/class/[SNAP:1.0beta15]-^[Ubuntu:14.04.1], [ADAM:0.14.0]-^[Spark:1.1.0-hadoop2.3], [ADAM:0.16.0]-^[Spark:1.2.1-hadoop2.3], [ADAM:0.15.0]-^[Spark:1.2.1-hadoop2.3], [Avocado:0.0.3]-^[Spark:1.2.1-hadoop2.3], [Spark:1.1.0-hadoop2.3]-^[Java:7u75-jdk], [Spark:1.1.0-hadoop2.4]-^[Java:7u75-jdk],[Spark:1.3.0-hadoop2.3]-^[Java:7u75-jdk], [Spark:1.2.1-hadoop2.3]-^[Java:7u75-jdk], [Java:7u75-jdk]-^[Ubuntu:14.04.1], [Hadoop:2.3.0]-^[Java:7u75-jdk], [Hadoop:2.6.0]-^[Java:7u75-jdk], [Spark:1.1.0-hadoop2.3]->[Hadoop:2.3.0], [Spark:1.2.1-hadoop2.3]->[Hadoop:2.3.0])