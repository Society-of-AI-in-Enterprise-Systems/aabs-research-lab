# Club hardware

Most tracks only need a laptop. If yours needs more:

| Machine | Good for | Not for |
| --- | --- | --- |
| DGX Spark-class machine (128 GB shared memory) | Running AI models locally, fine-tuning small ones | Long jobs that block everyone else |
| NVIDIA Jetson Nano | One small camera or vision model | Large models |
| School and ELAC servers | Databases, data pipelines, scheduled jobs | Training on a GPU |

**To use one:** ask Daniel in the group chat. Say which machine, for how long, and what you're running.

- Test on a small sample before the full run.
- Stop your jobs and delete big temporary files when you're done.
- Never leave business data on a shared machine without the owner's written OK.
- The DGX Spark uses an Arm processor, so check that your software supports Arm first.
