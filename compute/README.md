# Compute

| Machine | Good for | Not for |
| --- | --- | --- |
| DGX Spark-class machine (128 GB shared memory) | Running local AI models and agents, fine-tuning small models, anything that touches private business data | Long-running jobs that block everyone else |
| NVIDIA Jetson Nano | One small camera or vision model at the edge (e.g. a scale-and-camera station) | Large models; anything beyond a demo |
| School and ELAC servers | Databases, data pipelines, scheduled jobs, forecasting models | GPU-heavy training |
| Your laptop | Notebooks, small data, rule-based code | Anything with private data you don't own |

## Booking

The compute owner controls access and keeps the booking sheet.

1. Request time in the booking sheet: name, machine, hours, what you're running.
2. Default limit: 8 hours per booking on the Spark machine. Ask for more if you need it.
3. Clean up after yourself: stop your jobs, delete large temp files.
4. Never store business data on a shared machine without the owner's OK.

## Software notes

- The DGX Spark platform uses an Arm processor. Check that a package supports Arm before you plan around it.
- Test small first: a run on 1% of the data before the full run.
