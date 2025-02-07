CAP Theorem says on a network failure or network partition where one or few nodes fails, one can choose either Consistency or availability but not both in advance.

Consistency: Any client located anywhere has the same data. We can have strong consistency.

Availability: Every request should get proper response without exception, even few nodes fails.

Examples of Db with strong consistency: Google Spanner, MongoDB
Examples of Db with high availability: Cassandra, DynamoDb