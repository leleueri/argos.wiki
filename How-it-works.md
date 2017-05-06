Argos is based on akka and use JMX client to obtain metrocs from a cassandra node.

There are 5 main actor types in Argos:
* A MetricsProvider that is responsible to request Cassandra metrics through a JMX connection
* The Sentinels that check if a metrics value must rise  notification
* The Orchectrator used to manage a set of actors (SentinelsOrchestrator and AgentOrchectrator)
* An AgentGateway use to link the argos instance to the AgentOrchestrator
* The Notifiers used to send a notification rised by a sentinel.

An Argos instance may work in a "local" mode or in a "remote" mode. In the local mode, akka remote is disabled with the AgentGateway and the AgentOrchestrator switched off. In this mode, the Argos instance only sees only the configured Cassandra node and can't communicate with the other Argos instances.