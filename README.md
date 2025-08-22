# Apache Airflow StatsD Mapping Documentation

## Overview

This document describes the StatsD mapping configuration for Apache Airflow monitoring. The configuration transforms raw StatsD metrics emitted by Airflow into structured Prometheus-compatible metrics with meaningful labels and standardized naming conventions.

## Configuration Structure

The StatsD mapping is organized into three main metric types:

1. **Counters** - Track event occurrences and incremental values
2. **Gauges** - Track current state and snapshot values  
3. **Timers/Observers** - Track duration and timing metrics

All metrics follow the naming convention `af_agg_*` (Airflow Aggregated) to provide a consistent namespace.

## Metric Categories

### 1. Counters (Event Tracking)

Counters track the number of times specific events occur in Airflow.

#### Job Lifecycle Metrics
- **`af_agg_job_start`** - Job start events
- **`af_agg_job_end`** - Job completion events

#### Operator Performance Metrics
- **`af_agg_operator_failures`** - Failed operator executions
- **`af_agg_operator_successes`** - Successful operator executions

#### Task Instance Metrics
- **`af_agg_ti_failures`** - Task instance failures
- **`af_agg_ti_successes`** - Task instance successes
- **`af_agg_ti_start`** - Task instance starts (with DAG and task context)
- **`af_agg_ti_finish`** - Task instance completions (with state information)

#### Scheduler Health Metrics
- **`af_agg_scheduler_heartbeat`** - Scheduler heartbeat events
- **`af_agg_scheduler_tasks_killed_externally`** - Externally killed tasks
- **`af_agg_scheduler_tasks_running`** - Running task count changes
- **`af_agg_scheduler_tasks_starving`** - Starving task events
- **`af_agg_scheduler_orphaned_tasks_cleared`** - Orphaned tasks cleared
- **`af_agg_scheduler_orphaned_tasks_adopted`** - Orphaned tasks adopted
- **`af_agg_scheduler_critical_section_busy`** - Critical section busy events

#### System Health Metrics
- **`af_agg_zombies_killed`** - Zombie process cleanup events
- **`af_agg_dag_processing_processes`** - DAG processing process events
- **`af_agg_dag_callback_exceptions`** - DAG callback exceptions
- **`af_agg_sla_email_notification_failure`** - SLA email notification failures
- **`af_agg_celery_task_timeout_error`** - Celery task timeout errors

### 2. Gauges (Current State)

Gauges represent the current value of various system metrics.

#### DAG Processing Metrics
- **`af_agg_dagbag_size`** - Current number of DAGs in DagBag
- **`af_agg_dag_processing_import_errors`** - Current import error count
- **`af_agg_dag_processing_total_parse_time`** - Total parsing time
- **`af_agg_dag_processing_last_runtime`** - Last runtime per DAG file
- **`af_agg_dag_processing_last_run_seconds`** - Seconds since last run per DAG file
- **`af_agg_dag_processing_processor_timeouts`** - Current processor timeout count

#### Executor Metrics
- **`af_agg_executor_open_slots`** - Available executor slots
- **`af_agg_executor_queued_tasks`** - Tasks in queue
- **`af_agg_executor_running_tasks`** - Currently running tasks

#### Pool Metrics
- **`af_agg_pool_open_slots`** - Available slots per pool
- **`af_agg_pool_queued_slots`** - Queued slots per pool
- **`af_agg_pool_running_slots`** - Running slots per pool
- **`af_agg_pool_starving_tasks`** - Starving tasks per pool

#### Smart Sensor Metrics
- **`af_agg_smart_sensor_operator_poked_tasks`** - Tasks poked by smart sensor
- **`af_agg_smart_sensor_operator_poked_success`** - Successful pokes
- **`af_agg_smart_sensor_operator_poked_exception`** - Poke exceptions
- **`af_agg_smart_sensor_operator_exception_failures`** - Exception failures
- **`af_agg_smart_sensor_operator_infra_failures`** - Infrastructure failures

### 3. Timers/Observers (Duration Tracking)

Observers track timing and duration metrics.

#### DAG Execution Metrics
- **`af_agg_dagrun_dependency_check`** - DAG dependency check duration
- **`af_agg_dag_task_duration`** - Individual task execution duration
- **`af_agg_dag_processing_duration`** - DAG file processing duration

#### DAG Run Metrics
- **`af_agg_dagrun_duration_success`** - Successful DAG run duration
- **`af_agg_dagrun_duration_failed`** - Failed DAG run duration
- **`af_agg_dagrun_schedule_delay`** - DAG run scheduling delay
- **`af_agg_dagrun_first_task_scheduling_delay`** - First task scheduling delay

#### Scheduler Performance
- **`af_agg_scheduler_critical_section_duration`** - Critical section duration

## Label Structure

All metrics include contextual labels for filtering and grouping:

### Common Labels
- **`airflow_id`** - Identifies the Airflow instance (extracted from metric prefix)

### Context-Specific Labels
- **`job_name`** - Job identifier for job lifecycle metrics
- **`operator_name`** - Operator type for operator metrics
- **`dag_id`** - DAG identifier for DAG-specific metrics
- **`task_id`** - Task identifier for task-specific metrics
- **`state`** - Task/DAG execution state (success, failed, etc.)
- **`dag_file`** - DAG file name for processing metrics
- **`pool_name`** - Pool identifier for pool metrics

## Example Mappings

### Counter Example
```yaml
# Original StatsD metric: myairflow.my_operator_success_BashOperator
# Mapped to: af_agg_operator_successes{airflow_id="myairflow", operator_name="BashOperator"}
- match: "(.+)\\.operator_successes_(.+)$"
  match_metric_type: counter
  name: "af_agg_operator_successes"
  labels:
    airflow_id: "$1"
    operator_name: "$2"
```

### Gauge Example
```yaml
# Original StatsD metric: myairflow.pool.open_slots.default_pool
# Mapped to: af_agg_pool_open_slots{airflow_id="myairflow", pool_name="default_pool"}
- match: "*.pool.open_slots.*"
  match_metric_type: gauge
  name: "af_agg_pool_open_slots"
  labels:
    airflow_id: "$1"
    pool_name: "$2"
```

### Timer Example
```yaml
# Original StatsD metric: myairflow.dag.my_dag.my_task.duration
# Mapped to: af_agg_dag_task_duration{airflow_id="myairflow", dag_id="my_dag", task_id="my_task"}
- match: "*.dag.*.*.duration"
  match_metric_type: observer
  name: "af_agg_dag_task_duration"
  labels:
    airflow_id: "$1"
    dag_id: "$2"
    task_id: "$3"
```

## Usage

### Deployment
This configuration is typically deployed as part of the Airflow Helm chart values:

```yaml
statsd:
  enabled: true
  overrideMappings:
    # Include the mapping configuration here
```

### Monitoring Setup
1. **StatsD Exporter**: Deploys with the mapping configuration
2. **Prometheus**: Scrapes metrics from the StatsD exporter
3. **Grafana**: Visualizes the metrics using the standardized labels

### Alerting Examples
```yaml
# High task failure rate
- alert: HighTaskFailureRate
  expr: rate(af_agg_ti_failures[5m]) > 0.1
  labels:
    severity: warning

# Scheduler not responding
- alert: SchedulerHeartbeatMissing
  expr: rate(af_agg_scheduler_heartbeat[2m]) == 0
  labels:
    severity: critical

# DAG processing delays
- alert: DAGProcessingDelay
  expr: af_agg_dag_processing_last_run_seconds > 300
  labels:
    severity: warning
```

## Customization

### Adding New Metrics
To add custom metrics, follow this pattern:

```yaml
- match: "your.custom.metric.pattern.*"
  match_metric_type: counter|gauge|observer
  name: "af_agg_your_custom_metric"
  labels:
    airflow_id: "$1"
    custom_label: "$2"
```

### Modifying Existing Mappings
1. Update the regex pattern in the `match` field
2. Adjust label extraction using numbered capture groups
3. Ensure metric names follow the `af_agg_*` convention

### Best Practices
1. **Consistent Naming**: Use the `af_agg_` prefix for all Airflow metrics
2. **Meaningful Labels**: Include context that helps with filtering and grouping
3. **Metric Types**: Choose appropriate types (counter for events, gauge for states, observer for durations)
4. **Testing**: Test regex patterns with sample metric names before deployment

## Troubleshooting

### Common Issues
1. **Regex Not Matching**: Use tools like regex101.com to test patterns
2. **Missing Labels**: Ensure capture groups match the number of label references
3. **Wrong Metric Type**: Verify counter/gauge/observer selection matches the data type

### Validation
Monitor the StatsD exporter logs for mapping errors and unmatched metrics to ensure all Airflow metrics are being captured correctly.
