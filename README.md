# GROUNDHOG

**Make rare AWS bugs repeat on demand, then shrink them to a few steps.**

Built for **KAIROS 2027** by Team **Rapid Turtles**, Sathyabama Institute of Science and Technology, Chennai.

🎨 **Figma (screens, workflow, architecture):** https://www.figma.com/design/2GSlLIYbCJdU4quMy5u8S5  
📊 **Pitch deck:** https://docs.google.com/presentation/d/1k26RV68-uK1IB6IAAdXPpJtDkkDW4jph/edit?slide=id.p1#slide=id.p1

---

## The problem

AWS queues (SQS) can deliver the same message twice. If your code isn't ready for that, a customer who pays ₹1,000 once can be credited twice.

These bugs happen rarely and can't be reproduced, so normal tests miss them.

## What GROUNDHOG does

1. **Replay bad days:** runs your unchanged code in a fake AWS, with failures injected on purpose.
2. **Find the failing day:** every run has a number (a "seed"), so a failure can be replayed exactly.
3. **Shrink it:** cuts a long failure down to the few steps that cause it.
4. **Verify the fix:** replays the same day after your fix. It should now pass.

## Architecture

![GROUNDHOG AWS architecture](docs/architecture.png)

1. The developer starts a test sweep from the GROUNDHOG CLI.
2. API Gateway + Cognito pass it to the sweep orchestrator (Lambda).
3. Many Lambda workers each run one fake-AWS test day.
4. Failures go to S3 and results to DynamoDB. The shrinker cuts failures short, and Bedrock explains them (optional).
5. A canary checks the fake against real AWS. CloudWatch collects logs and alarms.

## How to run

```bash
git clone https://github.com/Pxrvn07/KAIROS-27-R1-Qualifier-GROUNDHOG.git
cd KAIROS-27-R1-Qualifier-GROUNDHOG
pip install -e .

groundhog sweep examples/payment_capture   # look for bugs
groundhog replay --seed 4812               # replay one failure
```

## Built with

Python · AWS Lambda · SQS · DynamoDB · S3 · CloudWatch · Amazon Bedrock (optional)

## Team

| Name | Role |
|---|---|
| Praveen Kumar M ([@pxrvn07](https://github.com/pxrvn07)) | Team lead |
| [Name] | [Role] |
| [Name] | [Role] |
