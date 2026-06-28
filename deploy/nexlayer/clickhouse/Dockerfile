FROM clickhouse/clickhouse-server:25.5.6

# SigNoz cluster + single-node config, rewritten for Nexlayer .pod DNS.
COPY config.xml /etc/clickhouse-server/config.xml
COPY users.xml /etc/clickhouse-server/users.xml
COPY cluster.xml /etc/clickhouse-server/config.d/cluster.xml
COPY listen.xml /etc/clickhouse-server/config.d/listen.xml

EXPOSE 8123 9000 9009
