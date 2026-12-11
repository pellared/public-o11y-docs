.. _go-otel-metrics:

**********************************************************************
Metrics and attributes collected by the Splunk Distribution of OTel Go
**********************************************************************

.. meta:: 
   :description: The Splunk Distribution of OpenTelemetry Go collects the following metrics.

The Splunk Distribution of OpenTelemetry Go collects runtime and custom metrics. To learn about the different metric types, see :ref:`metric-types`. 

For custom metrics instrumentation and instrument types, see :ref:`custom-metrics-go`.

.. _golang-otel-runtime-metrics:

Runtime metrics
================================================

The following runtime metrics are automatically collected and exported:

.. list-table:: 
   :header-rows: 1
   :widths: 35 25 40
   :width: 100%

   * - Metric
     - Type
     - Description
   * - ``go.config.gogc``
     - Up-down counter
     - Heap growth target percentage for garbage collection.
   * - ``go.goroutine.count``
     - Up-down counter
     - Number of live goroutines.
   * - ``go.memory.allocated``
     - Cumulative counter
     - Cumulative bytes allocated to the heap.
   * - ``go.memory.allocations``
     - Cumulative counter
     - Cumulative number of heap allocations.
   * - ``go.memory.gc.goal``
     - Up-down counter
     - Target heap size in bytes for the end of the garbage collection cycle.
   * - ``go.memory.limit``
     - Up-down counter
     - Go runtime memory limit in bytes, when configured.
   * - ``go.memory.used``
     - Up-down counter
     - Memory used by the Go runtime in bytes.
   * - ``go.processor.limit``
     - Up-down counter
     - Maximum number of operating system threads that can execute Go code at the same time.

To collect ``go.cpu.time`` or ``go.memory.gc.cycles``, add the metric names to the comma-separated ``OTEL_GO_X_RUNTIME_METRICS_OPTIN`` environment variable.

Version 1.37.0 removes the legacy runtime metrics and the ``OTEL_GO_X_DEPRECATED_RUNTIME_METRICS`` environment variable. Update dashboards and detectors that use the legacy names. For example, use ``go.goroutine.count`` in place of ``process.runtime.go.goroutines``.

.. _golang-otel-pool-metrics:

Connection pool metrics
================================================

The Splunk Distribution of OpenTelemetry Go instruments several connection pool implementations:

- ``splunksql``
- ``splunkmysql``
- ``splunkpgx``
- ``splunkgorm``
- ``splunksqlx``
- ``splunkpq``

Each of the connection pools reports a subset of the following metrics:

.. list-table:: 
  :header-rows: 1
  :widths: 40 10 50
  :width: 100%

  * - Metric
    - Type
    - Description
  * - ``db.client.connections.usage`` (Experimental)
    - Gauge
    - Number of connections that are currently in the state described by the ``state`` attribute.
  * - ``db.client.connections.max`` (Experimental)
    - Gauge
    - Maximum number of open connections allowed.
  * - ``db.client.connections.wait_time`` (Experimental)
    - Timer
    - Time it took to obtain an open connection from the pool.

The following attributes are available:

.. list-table:: 
  :header-rows: 1
  :widths: 40 60
  :width: 100%

  * - Tag
    - Value
  * - ``pool.name`` (Experimental)
    - Name of the connection pool. Applies to all connection pool metrics.
  * - ``state`` (Experimental)
    - State of the connection. Can be ``idle`` or ``used``. Only applies to the ``db.client.connections.usage`` metric.
