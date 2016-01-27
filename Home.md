This will explain how to generate maven documentation for nexus such as the [glyconvert](http://nexus.glycoinfo.org/content/sites/project/glyconvert/index.html) (for glycoinfo) and [batch](http://nexus.glycoinfo.org/content/sites/project/glytoucan/batch/) (for glytoucan).

checkout the [parent pom](https://github.com/glytoucan/pom-site) and api.glytoucan for configuration files.

```
git clone https://github.com/glytoucan/pom-site.git
git clone https://github.com/glytoucan/api.git
```

add the pom as a parent:
```
<parent>
    <groupId>org.glytoucan</groupId>
    <artifactId>boot-master-pom</artifactId>
    <version>0.24-SNAPSHOT</version>
    <relativePath>../pom-site/pom.xml</relativePath>
</parent>
```

set distribution management
```
<distributionManagement>
    <site>
        <id>glycoinfo-projects</id>
        <url>dav:http://nexus.glycoinfo.org/content/sites/project/YOURPROJECTNAME</url>
    </site>
</distributionManagement>
```

add properties, configure accordingly.

if in bitbucket, rename `github` to `bitbucket`.
```
<properties>
    <changelog.fileUri>${changelog.github.fileUri}</changelog.fileUri>
    <changelog.revision.fileUri>${changelog.revision.github.fileUri}</changelog.revision.fileUri>
    <cobertura.base.package>org.glytoucan.api</cobertura.base.package>
    <inceptionYear>2015</inceptionYear>
    <repository.domain>github.com</repository.domain>
    <repository.user>glytoucan</repository.user>
    <repository.name>api</repository.name>
  </properties>
```

copy config files:
```
cp -R ../api/code-analysis .
cp -R ../api/src/site ./src/
```

execute site:
```
mvn site:site
```

open in browser to check: `file://~/workspace/YOURPROJECT/target/site/index.html`

once ok, push.  [jenkins](http://jenkins.glycoinfo.org) needs to be configured to execute the site and deploy it to nexus.  please contact @aokinobu

git status should look like this:
```
aoki@whitebox:~/workspace/api$ git status
On branch master
Your branch is up-to-date with 'origin/master'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   pom.xml

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	code-analysis/
	src/site/

no changes added to commit (use "git add" and/or "git commit -a")
aoki@whitebox:~/workspace/api$

```
