# Computer vision, hardware and local AI

*Put together for Jared, open to anyone. These are suggestions, not an assignment.*

**Your starting point:** Computer vision, hardware, data, local AI models and wearables.

Cameras can now find, outline and measure almost any object without custom training. The challenge is making that work on a small, cheap device in a messy real place.

## Why now

Big open models did the hard part. What's missing is making them small, fast and accurate enough for a real counter, shelf or packing table.

## Top people to follow

| Who | Where | Why |
| --- | --- | --- |
| Song Han | MIT | Makes big AI models small enough for tiny devices |
| Fei-Fei Li | Stanford | Built ImageNet, now works on AI that understands 3D space |
| Kaiming He | MIT | Created some of the most used vision models |
| M. Khalid Jawed | UCLA | Co-author of *Measure Anything*, below. He's local, so email him |

## Schools leading this

MIT, Stanford, Carnegie Mellon and UC Berkeley. Close to home: UCLA, USC and Caltech.

## Companies shaping it

- **Tools and startups:** Roboflow, Ultralytics, World Labs.
- **Big players:** NVIDIA, Meta, Cognex, Zebra.
- **What stores and warehouses buy today:** Cubiscan-style measuring stations.

## Read these first

1. [Measure Anything](https://arxiv.org/abs/2412.03472v1): Measures real objects with a camera. It covers round, rod-like objects, so **boxes are still open**.
2. [Depth Anything](https://arxiv.org/html/2401.10891v1): Estimates distance from one normal photo.
3. [On Efficient Variants of Segment Anything](https://arxiv.org/pdf/2410.04960): A map of the smaller, faster versions.
4. [Deploying Vision Foundation Models on the Edge](https://personals.ac.upc.edu/rtous/publications/conf_2025iwann.pdf): What it takes to get one of these models onto a small device.

## What to learn

Python, OpenCV, PyTorch, camera calibration, labeling data, and shrinking models (ONNX, TensorRT, quantization).

**How to stand out:** Lots of people can run a demo on a laptop. Few can show accuracy, speed and cost on a real device.

## Who to interview

Computer vision engineers, robotics engineers, embedded engineers, warehouse automation technicians.

Ask them:

- What breaks when a vision model leaves the lab?
- How accurate does it have to be before someone pays for it?

See [how to reach out](../outreach/linkedin.md).

## How to spot breakthroughs

The CVPR conference, arXiv's computer vision section, Hugging Face model releases, NVIDIA's developer blog.

## A few ideas to get you thinking

Just examples. Use one, change it, or come up with your own.

| Type | Idea |
| --- | --- |
| Research | How close can a cheap camera get to a tape measure on 50 boxes? Compare small and large models. |
| Project | A local AI assistant on a wearable or small camera that never sends video to the cloud. |
| Business | A low-cost measuring station for small online sellers who overpay on shipping. |

**Not sure where to start?** The research idea. It feeds the club's package capture project, and *Measure Anything* leaves boxes open.

## Other directions to explore

- Wearables that help people who can't see or hear well
- Making fake training images when real ones are hard to get
- Sports, fitness or safety cameras that keep video private
- Robots that see and pick things up
- How small a model can get before it stops being useful

None of these fit? Even better. What do you do outside of class, and what would AI change about it?

## An easy first step

Measure 10 boxes by hand and with a phone photo plus Depth Anything. Write down the error.

> The Jetson Nano is an older, small board. Test the model on a laptop first, then see what fits.

---

*Written December 2026 with AI help. People change jobs and startups move fast, so check anything before you quote it. [Back to the main page](../README.md)*
