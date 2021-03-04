To provision a WildFly instance with the GraphQL feature pack, you need Galleon. Download a distribution from https://github.com/wildfly/galleon/releases and add its `bin` directory to your path. It contains the `galleon.sh` (and `galleon.bat`) script, which is what you need to run Galleon.

The `provision.xml` descriptor which tells Galleon what to provision can look like this:
```
<installation xmlns="urn:jboss:galleon:provisioning:3.0">
    <feature-pack location="wildfly@maven(org.jboss.universe:community-universe):current#21.0.0.Final">  <!-- WildFly version -->
        <default-configs inherit="false"/>
    </feature-pack>
    <feature-pack location="org.wildfly.extras.graphql:wildfly-microprofile-graphql-feature-pack:1.1.0.Final"> <!-- Feature pack version -->
        <default-configs inherit="false"/>
    </feature-pack>
    <config model="standalone" name="standalone.xml">
        <layers>
            <!-- The base server -->
            <include name="cloud-server"/>
            <include name="jmx-remoting"/>
            <include name="management"/>
            <!-- Layers from this FP -->
            <include name="microprofile-graphql"/>
        </layers>
    </config>
    <options>
        <option name="optional-packages" value="passive+"/>
    </options>
</installation>
```

The requested versions of WildFly and GraphQL feature pack are contained in the file, see the comments inline.
Make sure you use a valid combination of WildFly and feature pack versions - see [this document](https://github.com/wildfly-extras/wildfly-graphql-feature-pack/wiki/Supported-versions-and-future-versions-roadmap).
To run the provisioning, execute 
```
galleon.sh provision provision.xml --dir=wildfly
```
where --dir denotes the directory where you want to install the distribution