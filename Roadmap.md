# Roadmap of the extension

Vertx is used in WildFly by some microprofile subsystems, but the instances are managed by each subsystem with default configuration.
This extension provides a WildFly style of management model to configure the [VertxOptions](https://github.com/eclipse-vertx/vert.x/blob/4.5.9/src/main/java/io/vertx/core/VertxOptions.java) for the Vertx instance, and expose the Vertx instance using a CDI qualifier.

There is only one Vertx instance provided by the subsystem if configured, and it can be shared with other subsystems using a CDI qualifier.

* There is a goal to move this git repository to [wildfly-extras](https://github.com/wildfly-extras) organization for wider visibility.

* The default `1.x` branch is a dedicated branch for WildFly, any changes to `1.x` branch need to be driven by demand from WildFly community.

* The [github issues](https://github.com/gaol/wildfly-vertx-extension/issues/new) are used for each bug fix and feature request.

* Issues with [WildFly label](https://github.com/gaol/wildfly-vertx-extension/labels/WildFly) are used to track the changes for WildFly, thus to `1.x` branch.

* The [Stability level](https://github.com/wildfly/wildfly-core/blob/26.0.0.Beta5/version/src/main/java/org/jboss/as/version/Stability.java#L18) of this extension should get increased after some baking time and finally align with the level of other subsystems that consume it, like [Microprofile Reactive Messaging subsystem](https://github.com/wildfly/wildfly/tree/34.0.0.Beta1/microprofile/reactive-messaging-smallrye) and [MicroProfile Telemetry subsystem](https://github.com/wildfly/wildfly/tree/34.0.0.Beta1/microprofile/telemetry-smallrye).

