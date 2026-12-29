# Reference
## Jobs
<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">list_job_types</a>() -> ListJobTypesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all available job types with their capabilities, cost models, and required inputs. Public — no credential required.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.list_job_types()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">get_job_type_schema</a>(...) -> GetJobTypeSchemaResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get connector-neutral parameter field descriptors for a single GA job type. Returns flat typed fields (string, number, boolean, options, or json for nested params) plus the raw JSON Schema for advanced consumers. Used by the no-code connectors to render dynamic forms. Public — no credential required.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.get_job_type_schema(
    type="type",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `str` — Job type identifier (e.g., ffmpeg)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">validate_job</a>(...) -> ValidateJobResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Check a job request without running it. Free, and nothing is stored. Every job type gets the checks its schema makes. Job types with deeper checks also return each rule problem with a stable machine code, warnings, and `resolved`: every setting as the job would run it, defaults filled in. Fields that did not parse come back in `issues`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.validate_job(
    type="type",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `str` — The job type you would submit.
    
</dd>
</dl>

<dl>
<dd>

**inputs:** `typing.Optional[typing.Dict[str, typing.Any]]` — Exactly what you would send as `inputs`.
    
</dd>
</dl>

<dl>
<dd>

**params:** `typing.Optional[typing.Dict[str, typing.Any]]` — Exactly what you would send as `params`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">list_jobs</a>(...) -> ListJobsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List jobs for the authenticated organization. Supports filtering by status and type, with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.list_jobs(
    limit=50,
    offset=0,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**status:** `typing.Optional[ListJobsRequestStatus]` — Filter by job status
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[str]` — Filter by job type (e.g., ffmpeg)
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Page size (default 50, max 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Pagination offset (default 0)
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[ListJobsRequestSort]` — Sort field (default created)
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListJobsRequestOrder]` — Sort order (default desc)
    
</dd>
</dl>

<dl>
<dd>

**client:** `typing.Optional[str]` — Filter by originating client
    
</dd>
</dl>

<dl>
<dd>

**from:** `typing.Optional[int]` — Created-after (Unix ms)
    
</dd>
</dl>

<dl>
<dd>

**to:** `typing.Optional[int]` — Created-before (Unix ms)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">submit_job</a>(...) -> SubmitJobResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new media processing job. Specify the job type, input files, and processing parameters. Use GET /jobs/types to discover available types. Any URL input also takes a completed job's output (`{ "job": "job_..." }`, `job://job_...` or its /dl/ link) and inline `data:image|audio|video/...;base64,` media up to 10 MB. With `wait`, a new job or an idempotent replay is answered 202 with the full job as GET /jobs/{id} returns it, once it is terminal or the wait runs out: read `data.status`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.submit_job(
    request={
        "type": "ffprobe",
        "params": {
            "command": "https://cdn.rendobar.com/assets/examples/sample.mp4"
        }
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `SubmitJobRequestBody` 
    
</dd>
</dl>

<dl>
<dd>

**wait:** `typing.Optional[int]` — Seconds (0 to 45) to hold the response until the job is complete, failed or cancelled. When the time runs out the job is returned as it stands, never an error: poll GET /jobs/{id} again. Do not resubmit.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">get_job_stats</a>(...) -> GetJobStatsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Aggregate job stats for the authenticated org over a time window.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.get_job_stats()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**window:** `typing.Optional[GetJobStatsRequestWindow]` — Window (default 24h). `all` covers the org's whole history.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">get_job</a>(...) -> GetJobResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a specific job. If the job is complete with an output, includes a download URL.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.get_job(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID (e.g., job_abc123)
    
</dd>
</dl>

<dl>
<dd>

**wait:** `typing.Optional[int]` — Seconds (0 to 45) to hold the response until the job is complete, failed or cancelled. When the time runs out the job is returned as it stands, never an error: poll GET /jobs/{id} again. Do not resubmit.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">retry_deliveries</a>(...) -> RetryDeliveriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Put every failed delivery of a completed job back on the queue. Returns how many were retried; zero when nothing had failed or the output is no longer stored.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.retry_deliveries(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">cancel_job</a>(...) -> CancelJobResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel a waiting, dispatched or running job. A running job's upstream execution is stopped too. Completed, failed or already cancelled jobs cannot be cancelled.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.cancel_job(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID to cancel
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">download_job_output</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Stream the output file of a completed job. Only available for jobs with status 'complete' and an output file.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.download_job_output(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">get_job_logs</a>(...) -> GetJobLogsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve execution logs for a completed job. Returns structured log entries with timestamps, levels, and step associations.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.get_job_logs(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">get_job_resources</a>(...) -> GetJobResourcesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the recorded resource utilization series (CPU, memory, disk, network, GPU) for a job. Returns an empty array if none were persisted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.get_job_resources(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">get_job_metrics</a>(...) -> GetJobMetricsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated alias for GET /jobs/{id}/resources. Use /resources.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.get_job_metrics(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">get_job_throughput</a>(...) -> GetJobThroughputResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the recorded encode-throughput series (frames per second, realtime speed, frame index) for a job. Returns an empty array if the job produced none (e.g. a non-encode job).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.get_job_throughput(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">get_job_timings</a>(...) -> GetJobTimingsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns API + runner + queue timing breakdown for a single job. Lazy-loaded — not included in default job response.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.get_job_timings(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">get_job_live</a>(...) -> GetJobLiveResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns what a running job has reported so far: its steps, progress, recent logs and resource samples, as the same events the realtime stream sends. Read it once when you start watching a job mid-run, then follow the stream.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.get_job_live(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">get_job_share</a>(...) -> GetJobShareResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.get_job_share(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">create_job_share</a>(...) -> CreateJobShareResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Copies the job output to the public CDN bucket and returns a shareable URL. Requires Pro plan or higher.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.create_job_share(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">delete_job_share</a>(...) -> DeleteJobShareResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the shared copy from the public bucket and purges CDN cache.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.delete_job_share(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.jobs.<a href="src/rendobar/jobs/client.py">dispute_job</a>(...) -> DisputeJobResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Flags a job charge for manual admin review. All disputes — regardless of amount — go through admin discretion. No automatic refunds.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.jobs.dispute_job(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Job ID
    
</dd>
</dl>

<dl>
<dd>

**reason:** `typing.Optional[str]` — Reason for dispute
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Models
<details><summary><code>client.models.<a href="src/rendobar/models/client.py">list_models</a>(...) -> ListModelsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the generation models this workspace can run, with price tier, capabilities, what each is best for, its limits and its licence. Filter to a single job type with ?job=.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.models.list_models(
    job="image.generate",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**job:** `typing.Optional[str]` — Filter to models supporting this job type
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Status
<details><summary><code>client.status.<a href="src/rendobar/status/client.py">get_service_status</a>() -> GetServiceStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Current status of the Rendobar API, webhooks, realtime updates and each media API. Public, no credential required. Updated at most once a minute. The same information is on https://status.rendobar.com.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.status.get_service_status()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.status.<a href="src/rendobar/status/client.py">get_service_status_history</a>() -> GetServiceStatusHistoryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The worst overall status of each UTC day over the last 30 days, oldest first. Only days with a record are listed. Public, no credential required.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.status.get_service_status_history()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.status.<a href="src/rendobar/status/client.py">get_component_status</a>(...) -> GetComponentStatusResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Status of one component. Answers 200 when it is operational and 503 when it is degraded or down, so an uptime monitor can watch it directly.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.status.get_component_status(
    component="ffmpeg",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**component:** `str` — One of: api, webhooks, realtime, ffmpeg, compose, captions, image
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Compose
<details><summary><code>client.compose.<a href="src/rendobar/compose/client.py">validate_compose</a>(...) -> ValidateComposeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Check the `params` of a compose job without rendering anything. Free, and nothing is stored. Runs the same checks a submit runs, plus the timeline checks a render would otherwise fail on. The response carries the params as a render would read them: defaults filled in, and a timeline written in an older shape rewritten into the current one. It also runs the plan check: a video above your plan is `valid: false` with a problem at `["output"]` whose `upgradeTo` names the plan that renders it. A valid result carries `price`, the rate per minute of output and the fewest seconds a render bills.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.compose.validate_compose(
    params={
        "key": "value"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**params:** `typing.Dict[str, typing.Any]` — Exactly what you would send as `params` when creating a compose job.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compose.<a href="src/rendobar/compose/client.py">list_compose_effects</a>() -> ListComposeEffectsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every built-in effect an `effects` list takes, with its parameters, ranges, units, defaults and which parameters take keyframes. Each looks right written with nothing but its type.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.compose.list_compose_effects()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.compose.<a href="src/rendobar/compose/client.py">list_compose_engine_effects</a>() -> ListComposeEngineEffectsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Every filter an `engine` effect may name, {"type":"engine","filter":"...","params":{...}}, with its parameters and what each accepts. A filter a built-in effect already covers is not listed: use the built-in.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.compose.list_compose_engine_effects()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Billing
<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">get_billing_state</a>() -> GetBillingStateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns balance, plan, subscription, usage, and convenience flags for the dashboard.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.get_billing_state()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">get_billing_details</a>() -> GetBillingDetailsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

The name, address and tax IDs this organization's invoices are made out to. Null when nothing is on record yet, which is the case until the first payment. Edit them on the page GET /billing/payment-methods/portal-url opens.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.get_billing_details()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">update_billing_details</a>(...) -> UpdateBillingDetailsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sets the name, address and tax ID new invoices are made out to. Invoices already issued keep the details they were issued with. The tax ID is of the kind the address's country uses and replaces any the organization had; an EU VAT number is then checked with the EU's register, which GET /billing/details reports.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.update_billing_details(
    name="name",
    address={
        "line1": "line1",
        "city": "city",
        "country": "AD"
    },
    tax_id=None,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — The person or company invoices are made out to
    
</dd>
</dl>

<dl>
<dd>

**address:** `UpdateBillingDetailsRequestAddress` 
    
</dd>
</dl>

<dl>
<dd>

**tax_id:** `typing.Optional[str]` — The business tax number, such as a VAT number, of the kind the address's country uses. Null removes it
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">list_pending_payments</a>() -> ListPendingPaymentsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Payments that have not become credit: a bank debit still confirming, and one the bank returned in the last 7 days. None of them is in the balance. A confirmed payment leaves this list and appears in GET /billing/transactions.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.list_pending_payments()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">get_usage_by_client</a>(...) -> GetUsageByClientResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns job count and amount charged grouped by the client that submitted each job (dashboard, sdk, cli, mcp, n8n, api, or a custom tag), over the last N days.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.get_usage_by_client(
    days="30",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**days:** `typing.Optional[str]` — Lookback window in days (default: 30, max: 365)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">list_transactions</a>(...) -> ListTransactionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns paginated transaction history with amounts in dollars.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.list_transactions(
    page=1,
    limit=50,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number (default: 1)
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page (default: 50, max: 100)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">get_usage</a>(...) -> GetUsageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns aggregated usage in dollar amounts for a date range.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.get_usage(
    start="2026-03-01",
    end="2026-03-13",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**start:** `typing.Optional[str]` — Start date (YYYY-MM-DD). Defaults to first of current month.
    
</dd>
</dl>

<dl>
<dd>

**end:** `typing.Optional[str]` — End date (YYYY-MM-DD). Defaults to today.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">cancel_credit_schedule</a>()</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Recurring monthly credit top-ups are no longer offered, so this always answers 404. Does not affect the plan subscription.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.cancel_credit_schedule()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">create_credits_checkout</a>(...) -> CreateCreditsCheckoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a checkout session for a credit purchase. Minimum $10. Credits are bought once. A monthly top-up is not available, so a request with interval "month" is refused.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.create_credits_checkout(
    amount=1.1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**amount:** `float` — Amount in dollars (minimum $10)
    
</dd>
</dl>

<dl>
<dd>

**interval:** `typing.Optional[CreateCreditsCheckoutRequestInterval]` — Deprecated. A monthly top-up is not available, so "month" is refused. Omit it: credits are bought once. The field will be removed in the next major.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">start_plan_with_saved_method</a>(...) -> StartPlanWithSavedMethodResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts a first paid plan for an organization with no plan subscription, charged to its saved payment method with no checkout page. active: the plan is on and paid. pending: the plan is on and the payment confirms later, such as a bank debit. needs_checkout: nothing was started or charged. Create a plan checkout instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.start_plan_with_saved_method(
    plan="pro",
    attempt_id="attemptId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**plan:** `StartPlanWithSavedMethodRequestPlan` 
    
</dd>
</dl>

<dl>
<dd>

**attempt_id:** `str` — A value unique to this attempt. Repeating a request with the same value starts one plan.
    
</dd>
</dl>

<dl>
<dd>

**interval:** `typing.Optional[StartPlanWithSavedMethodRequestInterval]` — Billing period. Default "month".
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">purchase_credits_with_saved_method</a>(...) -> PurchaseCreditsWithSavedMethodResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Charges the organization's saved payment method for a one-time credit purchase, with no checkout page. paid: the credits are in the balance. pending: the method confirms later, such as a bank debit, and the credits are added then. needs_checkout: nothing was charged, because no method is saved or the charge needs the customer's approval. Create a checkout instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.purchase_credits_with_saved_method(
    amount=1.1,
    attempt_id="attemptId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**amount:** `float` — Amount in dollars, from $10 to $10000
    
</dd>
</dl>

<dl>
<dd>

**attempt_id:** `str` — A value unique to this attempt. Repeating a request with the same value charges once.
    
</dd>
</dl>

<dl>
<dd>

**payment_method_id:** `typing.Optional[str]` — Which saved method to charge, one of GET /billing/state chargeableMethods. Omitted: the default. A method that is not this organization's is not charged (needs_checkout).
    
</dd>
</dl>

<dl>
<dd>

**auto_recharge:** `typing.Optional[PurchaseCreditsWithSavedMethodRequestAutoRecharge]` — Turn on automatic recharge with these terms once this purchase is paid: at once for a card, when it clears for a bank debit. The method charged becomes the default, which recharges charge. Omitted: automatic recharge is left as it is.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">get_checkout_state</a>(...) -> GetCheckoutStateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Where a checkout this organization opened stands. "paid" means the payment went through. "pending" means the customer authorized a payment that confirms later, such as a bank debit: credits are added when it clears. "open" means the customer has not finished it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.get_checkout_state(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — The checkoutId returned when the checkout was created
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">create_plan_checkout</a>(...) -> CreatePlanCheckoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts a paid plan (Pro $9/mo, Studio $39/mo, Max $99/mo). An org with no plan subscription gets a checkout session. One already on another paid plan has that subscription moved to the new plan, billed or credited pro rata, and no second subscription is opened.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.create_plan_checkout(
    plan="pro",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**plan:** `CreatePlanCheckoutRequestPlan` 
    
</dd>
</dl>

<dl>
<dd>

**interval:** `typing.Optional[CreatePlanCheckoutRequestInterval]` — Billing period of a new subscription. "year" is billed once for 10 months. Default "month". For an org already on a paid plan it is the period after the change: omit it to keep the current one, or move between monthly and yearly.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">create_pro_checkout</a>() -> CreateProCheckoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated: use POST /billing/checkout/plan with { "plan": "pro" }. Creates a checkout session for the Pro subscription ($9/mo).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.create_pro_checkout()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">get_auto_recharge</a>() -> GetAutoRechargeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Whether the org's saved payment method is charged when its balance runs low, on what terms, and how much was charged this month.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.get_auto_recharge()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">set_auto_recharge</a>(...) -> SetAutoRechargeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Turning it on needs a saved payment method, an amount of at least $25, a monthly limit no smaller than the amount, and consent: true. Each recharge is charged to the saved card with no further confirmation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.set_auto_recharge(
    request={
        "enabled": True
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `SetAutoRechargeRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">create_card_setup</a>() -> CreateCardSetupResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a hosted page that saves a payment method and charges nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.create_card_setup()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">update_subscription</a>(...) -> UpdateSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel or reactivate a paid plan subscription. cancelAtPeriodEnd=true cancels at period end; false reactivates.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.update_subscription(
    cancel_at_period_end=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**cancel_at_period_end:** `bool` — true cancels the subscription at period end; false reactivates it
    
</dd>
</dl>

<dl>
<dd>

**reason:** `typing.Optional[UpdateSubscriptionRequestReason]` — Why the plan is being cancelled. Read only with cancelAtPeriodEnd true
    
</dd>
</dl>

<dl>
<dd>

**comment:** `typing.Optional[str]` — The customer's own words on why. Read only with cancelAtPeriodEnd true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">cancel_scheduled_plan_change</a>()</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Drops a move to a cheaper plan, or to monthly billing, that waits for the end of the paid period. The plan then renews as it is.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.cancel_scheduled_plan_change()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">list_invoices</a>(...) -> ListInvoicesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the invoices and orders (subscriptions and one-time purchases) of the current organization, newest first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.list_invoices(
    page=1,
    limit=20,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number (default: 1)
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page (default: 20, max: 50)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">get_invoice_pdf</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Redirects to the invoice PDF of an order. Answers 409 when the order cannot have an invoice. If it has a receipt, the receipt route serves its document.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.get_invoice_pdf(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Order ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">get_receipt_pdf</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Redirects to the receipt PDF of an order. Answers 404 when the order has no receipt.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.get_receipt_pdf(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Order ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">get_billing_document</a>(...) -> GetBillingDocumentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns one invoice or receipt of the current organization: seller, buyer, lines, tax, totals and how it was paid. Every figure is the payment provider's. A purchase made before the move to the current provider has no document here; its PDF routes serve the files it has.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.get_billing_document(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Invoice or receipt ID, as GET /billing/history lists it
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">list_payment_methods</a>() -> ListPaymentMethodsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the payment methods saved for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.list_payment_methods()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">get_billing_portal_url</a>() -> GetBillingPortalUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a pre-authenticated link to the payment provider's hosted page for managing payment methods, invoices and the subscription.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.get_billing_portal_url()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">delete_payment_method</a>(...) -> DeletePaymentMethodResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a saved payment method from the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.delete_payment_method(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Payment method ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">set_default_payment_method</a>(...) -> SetDefaultPaymentMethodResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks a saved payment method as the default. Renewals and automatic recharges charge it. A plan whose renewal went unpaid is charged to it at once, and `overdue` says how that went.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.set_default_payment_method(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Payment method ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.billing.<a href="src/rendobar/billing/client.py">set_backup_payment_method</a>(...) -> SetBackupPaymentMethodResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks a saved payment method as the backup. When the default is refused for a renewal or an automatic recharge, the backup is charged once. One backup at a time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.billing.set_backup_payment_method(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Payment method ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Notifications
<details><summary><code>client.notifications.<a href="src/rendobar/notifications/client.py">list_notifications</a>() -> ListNotificationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Newest 50 notifications for the organization, with the calling user's read state. `meta.unread` counts unread among those 50.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.notifications.list_notifications()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.notifications.<a href="src/rendobar/notifications/client.py">mark_notifications_read</a>(...) -> MarkNotificationsReadResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks the given notifications read for the calling user. Unknown or other-org ids are ignored.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.notifications.mark_notifications_read(
    ids=[
        "ids"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**ids:** `typing.List[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations
<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">list_orgs</a>() -> ListOrgsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all organizations the authenticated user is a member of, with their role and plan in each, in the order they were joined.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.list_orgs()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">create_org</a>(...) -> CreateOrgResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new organization. The authenticated user becomes its first Owner. A free-tier subscription and $0 balance are provisioned automatically. Maximum 5 organizations per user.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.create_org(
    name="name",
    slug="slug",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**slug:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">get_org_logo</a>(...) -> typing.Iterator[bytes]</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the logo of a workspace the caller is a member of, as an image. Use the logoUrl from GET /orgs, which changes when the logo does.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.get_org_logo(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Workspace ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">get_current_org</a>() -> GetCurrentOrgResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns complete information about the authenticated organization, including basic details, subscription status, plan configuration (limits, features), and current balance. For plan limits without billing data, use GET /account/capabilities, which needs no scope.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.get_current_org()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">delete_org</a>()</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently delete the authenticated organization and all associated data. Requires the workspace:delete permission (Owner). Cancels any active subscription. This action is irreversible.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.delete_org()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">update_org</a>(...) -> UpdateOrgResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the name, slug and/or logo of the authenticated organization. The logo is a base64 image data URL, or null to remove it. Requires the settings:manage permission (Owner or Admin).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.update_org()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**slug:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**logo:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">send_exit_feedback</a>(...) -> SendExitFeedbackResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Optional. Requires the workspace:delete permission (Owner). Sent just before deleting the organization. Stored anonymously, with no organization or user id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.send_exit_feedback(
    reason="missing_feature",
    comment=None,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**reason:** `SendExitFeedbackRequestReason` 
    
</dd>
</dl>

<dl>
<dd>

**comment:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">get_org_settings</a>() -> GetOrgSettingsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the current organization's settings, including region preference and billing email opt-out.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.get_org_settings()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">update_org_settings</a>(...) -> UpdateOrgSettingsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update region preference, billing email opt-out and/or the product analytics opt-out for the current organization. Partial patch — omit fields to leave them unchanged. Pinning region 'auto' is rejected; choose a specific region first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.update_org_settings()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**billing_emails_enabled:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**default_region:** `typing.Optional[UpdateOrgSettingsRequestDefaultRegion]` 
    
</dd>
</dl>

<dl>
<dd>

**region_pinned:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**product_analytics_enabled:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**renewal_receipts_enabled:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">get_callback_secret</a>() -> GetCallbackSecretResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the org's stable secret for verifying signed per-job callbacks (jobs submitted with callback.verify=true). Generated on first fetch, then stable until rotated. Verify a signed callback with the SDK's verifyWebhook(rawBody, headers, secret) — the scheme is identical.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.get_callback_secret()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">rotate_callback_secret</a>() -> RotateCallbackSecretResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates a new callback signing secret and returns it. Callbacks delivered after rotation are signed with the new secret, so update your verifier promptly (there is no dual-secret window).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.rotate_callback_secret()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">list_org_audit_log</a>(...) -> ListOrgAuditLogResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Changes to API keys, members, webhooks, connected storage and workspace settings, newest first. Owners and Admins only, on a plan with the audit log.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.list_org_audit_log()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**before:** `typing.Optional[int]` — Return entries older than this Unix ms, from the previous page's nextBefore
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">invite_org_member</a>(...) -> InviteOrgMemberResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send an invitation to join the current organization. Needs the Admin or Owner role. Only an Owner can invite an Owner, and only from the dashboard: no API key or connected app can.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.invite_org_member(
    email="teammate@example.com",
    role="owner",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**email:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**role:** `InviteOrgMemberRequestRole` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">invite_org_members</a>(...) -> InviteOrgMembersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send invitations to several addresses at once. People already in the workspace, addresses with a live pending invitation, repeats and malformed addresses are skipped and reported in `skipped`. The whole batch has to fit the plan's seats, or none is sent. Needs the Admin or Owner role, or an API key with `team:write`. Only an Owner can invite Owners, and only from the dashboard.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.invite_org_members(
    emails=[
        "teammate@example.com"
    ],
    role="owner",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**emails:** `typing.List[str]` 
    
</dd>
</dl>

<dl>
<dd>

**role:** `InviteOrgMembersRequestRole` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">resend_org_invitation</a>(...) -> ResendOrgInvitationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send a pending invitation again and give it a fresh 7 days. Works after it has expired. The person resending becomes the inviter, so accept and decline notices go to them. An invitation that was accepted, declined or revoked cannot be resent. If the email cannot be sent the invitation keeps its old expiry. Only an Owner at the dashboard can resend an Owner invitation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.resend_org_invitation(
    invitation_id="inv_abc123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invitation_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">remove_org_member</a>(...) -> RemoveOrgMemberResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a member from the organization. Admins and Owners remove others, and only an Owner at the dashboard removes an Owner. Any member can remove themselves to leave. A workspace keeps at least one Owner, so its last Owner cannot leave or be removed. Every Owner is emailed when an Owner goes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.remove_org_member(
    member_id="mem_abc123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**member_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">update_org_member_role</a>(...) -> UpdateOrgMemberRoleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Change a member's role. Admins and Owners change Admins and Members. Only an Owner makes someone an Owner or changes an Owner's role, and only from the dashboard: no API key or connected app can. A workspace keeps at least one Owner, so its last Owner cannot be demoted. Every Owner is emailed when the Owners change.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.update_org_member_role(
    member_id="mem_abc123",
    role="owner",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**member_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**role:** `UpdateOrgMemberRoleRequestRole` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">revoke_org_invitation</a>(...) -> RevokeOrgInvitationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel a pending invitation. Requires owner or admin role.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.revoke_org_invitation(
    invitation_id="inv_abc123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invitation_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/rendobar/organizations/client.py">preview_invitation</a>(...) -> PreviewInvitationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Read what an invitation offers before signing in: the workspace, who invited you, the role, and whether it can still be accepted. Public, and it changes nothing.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.organizations.preview_invitation(
    id="inv_abc123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Account
<details><summary><code>client.account.<a href="src/rendobar/account/client.py">get_account_capabilities</a>() -> GetAccountCapabilitiesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Plan limits and enabled features for the authenticated account. Use this to validate input before submitting a job. Contains no billing data.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.account.get_account_capabilities()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## API Keys
<details><summary><code>client.api_keys.<a href="src/rendobar/api_keys/client.py">list_api_keys</a>() -> ListApiKeysResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns every API key in the current workspace, whoever created it, including disabled ones. Key values are never returned after creation. Each key names its creator and its scopes, and says whether the caller may manage it.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.api_keys.list_api_keys()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.api_keys.<a href="src/rendobar/api_keys/client.py">create_api_key</a>(...) -> CreateApiKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new API key for the current workspace. The key belongs to the workspace and keeps working if its creator leaves. What it may do is its scopes, which never follow its creator's role. The full key value is returned **only once**. Store it securely, it cannot be retrieved again.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.api_keys.create_api_key()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `typing.Optional[str]` — Descriptive name for the key (defaults to 'API Key')
    
</dd>
</dl>

<dl>
<dd>

**expires_in:** `typing.Optional[int]` — Expiration in seconds (e.g., 2592000 = 30 days). Omit for no expiry.
    
</dd>
</dl>

<dl>
<dd>

**scopes:** `typing.Optional[typing.List[str]]` — What this key may do. Defaults to everything your role can grant. Never more than you can do yourself, and never keys:write, which a key can never hold. `write` includes `read` for the same resource.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.api_keys.<a href="src/rendobar/api_keys/client.py">revoke_api_key</a>(...) -> RevokeApiKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently revokes an API key in the workspace. Needs the Admin or Owner role, whoever created the key. Cannot be undone.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.api_keys.revoke_api_key(
    id="key_abc123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — API key ID to revoke
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.api_keys.<a href="src/rendobar/api_keys/client.py">update_api_key</a>(...) -> UpdateApiKeyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Rename an API key, or enable or disable it. A key's scopes are fixed when it is created. Disabling immediately blocks the key without deleting it. Needs the Admin or Owner role, whoever created the key.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.api_keys.update_api_key(
    id="key_abc123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**enabled:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Assets
<details><summary><code>client.assets.<a href="src/rendobar/assets/client.py">list_assets</a>(...) -> ListAssetsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of assets for the authenticated organization. Use scope=system to list system-provided assets instead.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.assets.list_assets()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**kind:** `typing.Optional[ListAssetsRequestKind]` — Filter by asset kind
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[ListAssetsRequestScope]` — Filter by scope (defaults to org assets)
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[ListAssetsRequestStatus]` — Filter by status
    
</dd>
</dl>

<dl>
<dd>

**lifecycle:** `typing.Optional[ListAssetsRequestLifecycle]` — Filter by lifecycle
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page (default 50, max 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset for pagination (default 0)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/rendobar/assets/client.py">create_asset</a>(...) -> CreateAssetAnswer</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a pending asset and returns presigned upload URL(s). Files at or below the single-PUT threshold get one PUT URL; larger files get multipart part URLs. If a ready asset with the same checksum already exists, the existing asset is returned (deduplicated).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.assets.create_asset(
    filename="filename",
    size=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**filename:** `str` — Original filename
    
</dd>
</dl>

<dl>
<dd>

**size:** `int` — File size in bytes
    
</dd>
</dl>

<dl>
<dd>

**content_type:** `typing.Optional[str]` — MIME content type
    
</dd>
</dl>

<dl>
<dd>

**checksum:** `typing.Optional[str]` — Client-declared sha256 (enables dedup)
    
</dd>
</dl>

<dl>
<dd>

**lifecycle:** `typing.Optional[CreateAssetRequestLifecycle]` — Storage lifecycle (defaults to ephemeral)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/rendobar/assets/client.py">list_asset_templates</a>(...) -> ListAssetTemplatesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Convenience endpoint that returns system-provided PSD templates. Equivalent to GET /assets?scope=system&kind=psd_template.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.assets.list_asset_templates()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Items per page (default 50, max 100)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset for pagination (default 0)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/rendobar/assets/client.py">get_asset</a>(...) -> GetAssetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single asset by ID. Users can access their own org's assets and system-scoped assets.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.assets.get_asset(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Asset ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/rendobar/assets/client.py">delete_asset</a>(...) -> DeleteAssetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes an asset record and its associated R2 object. System-scoped assets cannot be deleted.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.assets.delete_asset(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Asset ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/rendobar/assets/client.py">complete_asset_upload</a>(...) -> CompleteAssetUploadResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Verifies the uploaded object exists in storage, enforces the plan size limit and storage quota, and marks the asset ready. For multipart uploads, supply the part etags to assemble the object first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.assets.complete_asset_upload(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Asset ID
    
</dd>
</dl>

<dl>
<dd>

**parts:** `typing.Optional[typing.List[CompleteAssetUploadRequestPartsItem]]` — Multipart part etags (required for multipart uploads)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/rendobar/assets/client.py">download_asset</a>(...) -> DownloadAssetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a short-lived presigned GET URL for a ready asset's object.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.assets.download_asset(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Asset ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/rendobar/assets/client.py">get_asset_content</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Redirects to a short-lived presigned GET URL for a ready asset's object.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.assets.get_asset_content(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Asset ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/rendobar/assets/client.py">get_asset_preview</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the preprocessed thumbnail PNG for an asset.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.assets.get_asset_preview(
    id="id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Asset ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Team
<details><summary><code>client.team.<a href="src/rendobar/team/client.py">invite_team_member</a>(...) -> InviteTeamMemberResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send an invitation to join the organization. Requires owner or admin role.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.team.invite_team_member(
    email="colleague@company.com",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**email:** `str` — Email address to invite
    
</dd>
</dl>

<dl>
<dd>

**role:** `typing.Optional[InviteTeamMemberRequestRole]` — Role for the invited member
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.<a href="src/rendobar/team/client.py">update_team_member_role</a>(...) -> UpdateTeamMemberRoleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a member's role within the organization. Requires owner or admin role.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.team.update_team_member_role(
    member_id="mem_abc123",
    role="admin",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**member_id:** `str` — Member ID to update
    
</dd>
</dl>

<dl>
<dd>

**role:** `UpdateTeamMemberRoleRequestRole` — New role for the member
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.<a href="src/rendobar/team/client.py">remove_team_member</a>(...) -> RemoveTeamMemberResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove a member from the organization. Owner/admin can remove others. Any member can remove themselves (leave).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.team.remove_team_member(
    member_id="mem_abc123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**member_id:** `str` — Member ID to remove
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.team.<a href="src/rendobar/team/client.py">revoke_team_invitation</a>(...) -> RevokeTeamInvitationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel a pending invitation. Requires owner or admin role.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.team.revoke_team_invitation(
    invitation_id="inv_abc123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invitation_id:** `str` — Invitation ID to revoke
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Webhooks
<details><summary><code>client.webhooks.<a href="src/rendobar/webhooks/client.py">list_webhook_endpoints</a>() -> ListWebhookEndpointsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all webhook endpoints for the organization (including inactive). Signing secrets are masked.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.webhooks.list_webhook_endpoints()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/rendobar/webhooks/client.py">create_webhook_endpoint</a>(...) -> CreateWebhookEndpointResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new webhook endpoint for the organization. Returns the signing secret in plaintext -- store it securely, it will not be shown again.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.webhooks.create_webhook_endpoint(
    name="name",
    url="url",
    subscribed_events=[
        "job.created"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — Endpoint name (1-50 chars)
    
</dd>
</dl>

<dl>
<dd>

**url:** `str` — Webhook endpoint URL (HTTPS only)
    
</dd>
</dl>

<dl>
<dd>

**subscribed_events:** `typing.List[CreateWebhookEndpointRequestSubscribedEventsItem]` — Events to subscribe to
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/rendobar/webhooks/client.py">get_webhook_endpoint</a>(...) -> GetWebhookEndpointResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single webhook endpoint by ID. Signing secret is masked.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.webhooks.get_webhook_endpoint(
    id="whe_abc123def456",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Webhook endpoint ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/rendobar/webhooks/client.py">delete_webhook_endpoint</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently delete a webhook endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.webhooks.delete_webhook_endpoint(
    id="whe_abc123def456",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Webhook endpoint ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/rendobar/webhooks/client.py">update_webhook_endpoint</a>(...) -> UpdateWebhookEndpointResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an existing webhook endpoint. All fields are optional. Changing the URL resets the failure counter. Re-enabling an endpoint clears the disabled reason and resets the failure counter.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.webhooks.update_webhook_endpoint(
    id="whe_abc123def456",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Webhook endpoint ID
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Endpoint name (1-50 chars)
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — Webhook endpoint URL (HTTPS only)
    
</dd>
</dl>

<dl>
<dd>

**subscribed_events:** `typing.Optional[typing.List[UpdateWebhookEndpointRequestSubscribedEventsItem]]` — Events to subscribe to
    
</dd>
</dl>

<dl>
<dd>

**active:** `typing.Optional[bool]` — Enable or disable the endpoint
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/rendobar/webhooks/client.py">rotate_webhook_secret</a>(...) -> RotateWebhookSecretResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Rotate the signing secret for a webhook endpoint. The previous secret remains valid for 24 hours. Can only be called once per 24 hours.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.webhooks.rotate_webhook_secret(
    id="whe_abc123def456",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Webhook endpoint ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/rendobar/webhooks/client.py">test_webhook_endpoint</a>(...) -> TestWebhookEndpointResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Send a test webhook event to the endpoint. Works even if the endpoint is disabled. Rate limited to 10 per minute per organization, shared with manual retries.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.webhooks.test_webhook_endpoint(
    id="whe_abc123def456",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Webhook endpoint ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/rendobar/webhooks/client.py">list_webhook_deliveries</a>(...) -> ListWebhookDeliveriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns webhook deliveries for the organization with optional filters. Includes the endpoint name via JOIN.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.webhooks.list_webhook_deliveries()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**endpoint_id:** `typing.Optional[str]` — Filter by endpoint ID
    
</dd>
</dl>

<dl>
<dd>

**event:** `typing.Optional[str]` — Filter by event type
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[ListWebhookDeliveriesRequestStatus]` — Filter by delivery status
    
</dd>
</dl>

<dl>
<dd>

**job_id:** `typing.Optional[str]` — Filter by job ID
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Number of results (1-100, default 50)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `typing.Optional[int]` — Offset for pagination (default 0)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.webhooks.<a href="src/rendobar/webhooks/client.py">retry_webhook_delivery</a>(...) -> RetryWebhookDeliveryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Manually retry a failed or cancelled webhook delivery. The delivery is re-enqueued for processing, even to a disabled endpoint. Shares the limit of 10 per minute per organization with test events.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.webhooks.retry_webhook_delivery(
    id="whd_abc123def456",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` — Webhook delivery ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Storage
<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">list_storage</a>() -> ListStorageResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.list_storage()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">create_storage</a>(...) -> CreateStorageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Connect your own bucket under an id you choose. The credentials are verified with a write, read and delete probe before anything is stored, encrypted at rest, and never returned. For R2, a Cloudflare API token may stand in for the keys: it is exchanged for the key pair it represents and not kept.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.create_storage(
    request={
        "provider": "r2",
        "credentials": {
            "type": "keys",
            "access_key_id": "accessKeyId",
            "secret_access_key": "secretAccessKey"
        },
        "id": "id",
        "bucket": "bucket"
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `CreateStorageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">look_up_s3bucket</a>(...) -> LookUpS3BucketResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

What an unsigned HEAD can tell you about a bucket before anyone has credentials for it: whether the name is taken, and by which region. It cannot say whether the bucket is yours, because S3 names are global. For the connect form, so a name that will not work is answered in the field rather than two minutes later in the AWS console.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.look_up_s3bucket(
    name="name",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">list_account_buckets</a>(...) -> ListAccountBucketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Names only, read through a connection this org already has, so the next bucket can be picked from a list instead of typed. Empty is ordinary rather than an error: an org with no connection on that provider, an AWS role granted before s3:ListAllMyBuckets existed, the bucket-scoped IAM policy we print, or an R2 token scoped to one bucket. The form falls back to a typed name in every one of those cases.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.list_account_buckets()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `typing.Optional[ListAccountBucketsRequestProvider]` — Which of this org's connections to ask. Only providers whose account root answers a bucket listing.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">prepare_aws_storage</a>(...) -> PrepareAwsStorageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a pending connection and returns a CloudFormation quick-create link. The stack makes a role that trusts Rendobar's own OpenID issuer for this connection alone and reports back; no access keys exist anywhere. The response also carries the trust policy and Terraform for a hand-made role, finished with a PATCH carrying the role ARN.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.prepare_aws_storage(
    id="id",
    bucket="bucket",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**bucket:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**region:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**public_base_url:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**create_bucket:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**access:** `typing.Optional[PrepareAwsStorageRequestAccess]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">start_supabase_storage</a>() -> StartSupabaseStorageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the Supabase authorization URL to send the person to. When they return, list the projects the sign-in can see with the state, then finish one as a connection. The grant is read twice and forgotten; the vault keeps the project's own S3 session credential.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.start_supabase_storage()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">get_supabase_session</a>(...) -> GetSupabaseSessionResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.get_supabase_session(
    state="state",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**state:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">list_supabase_buckets</a>(...) -> ListSupabaseBucketsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Read as the project's service role, with the sign-in's grant. The grant stays where it is.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.list_supabase_buckets(
    state="state",
    project_ref="projectRef",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**state:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**project_ref:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">finish_supabase_storage</a>(...) -> FinishSupabaseStorageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reads the chosen project's keys with the sign-in's grant, probes the bucket with the project's S3 session credential, stores that credential encrypted, and forgets the grant.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.finish_supabase_storage(
    state="state",
    project_ref="projectRef",
    id="id",
    bucket="bucket",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**state:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**project_ref:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**bucket:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**public_base_url:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**create_bucket:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">get_storage</a>(...) -> GetStorageResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.get_storage(
    id="prod-media",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">delete_storage</a>(...)</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.delete_storage(
    id="prod-media",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">update_storage</a>(...) -> UpdateStorageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

New credentials are probed before they replace the old ones. Rotation is this update; there is no separate rotate call.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.update_storage(
    id="prod-media",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**credentials:** `typing.Optional[UpdateStorageRequestCredentials]` 
    
</dd>
</dl>

<dl>
<dd>

**public_base_url:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**path_template:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**on_conflict:** `typing.Optional[UpdateStorageRequestOnConflict]` 
    
</dd>
</dl>

<dl>
<dd>

**default_destination:** `typing.Optional[bool]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">test_storage</a>(...) -> TestStorageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Writes a zero-byte marker, reads it back and deletes it. `ok` reflects the write check; a failed read means sources from this storage will fail; a skipped delete means the connection cannot delete, which is the setup we recommend.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.test_storage(
    id="prod-media",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">get_storage_stats</a>(...) -> GetStorageStatsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deliveries a day for the last 30 days, measured throughput over recent deliveries, the bytes and files written all time, and the last test write's round trip. Counts and rates only; no object names.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.get_storage_stats(
    id="prod-media",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.storage.<a href="src/rendobar/storage/client.py">list_storage_objects</a>(...) -> ListStorageObjectsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

One page of folders and files directly under `prefix` (empty for the root). Up to 1000 keys per page; pass `cursor` for the next page. The bucket's own listing permission applies.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.storage.list_storage_objects(
    id="prod-media",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**prefix:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Upload Sessions
<details><summary><code>client.upload_sessions.<a href="src/rendobar/upload_sessions/client.py">get_upload_session</a>(...) -> GetUploadSessionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the session's status, expiry, and the assets uploaded through it so far. A 'done' session stays viewable here (only 'expired' 410s). The token is the sole credential — no API key required.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.upload_sessions.get_upload_session(
    token="token",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**token:** `str` — Upload session bearer token
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.upload_sessions.<a href="src/rendobar/upload_sessions/client.py">add_upload_session_file</a>(...) -> AddUploadSessionFileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a pending asset and returns presigned upload URL(s), gated by the session's remaining file count and the org's plan size limit.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.upload_sessions.add_upload_session_file(
    token="token",
    filename="filename",
    size=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**token:** `str` — Upload session bearer token
    
</dd>
</dl>

<dl>
<dd>

**filename:** `str` — Original filename
    
</dd>
</dl>

<dl>
<dd>

**size:** `int` — File size in bytes
    
</dd>
</dl>

<dl>
<dd>

**content_type:** `typing.Optional[str]` — MIME content type
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.upload_sessions.<a href="src/rendobar/upload_sessions/client.py">complete_upload_session_file</a>(...) -> CompleteUploadSessionFileResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Verifies the uploaded object landed in storage and marks the asset ready. assetId must have been returned by a prior POST to this same session.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.upload_sessions.complete_upload_session_file(
    token="token",
    asset_id="assetId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**token:** `str` — Upload session bearer token
    
</dd>
</dl>

<dl>
<dd>

**asset_id:** `str` — Asset ID returned by POST /files
    
</dd>
</dl>

<dl>
<dd>

**parts:** `typing.Optional[typing.List[CompleteUploadSessionFileRequestPartsItem]]` — Multipart part etags (required for multipart uploads)
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.upload_sessions.<a href="src/rendobar/upload_sessions/client.py">complete_upload_session</a>(...) -> CompleteUploadSessionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks the session done (the page's finish button). Any MCP tool waiting on this session's completion observes the status flip.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from rendobar import GeneratedClient
from rendobar.environment import GeneratedClientEnvironment

client = GeneratedClient(
    token="<token>",
    environment=GeneratedClientEnvironment.DEFAULT,
)

client.upload_sessions.complete_upload_session(
    token="token",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**token:** `str` — Upload session bearer token
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

