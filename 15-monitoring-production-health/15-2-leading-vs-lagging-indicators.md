### 15.2 Leading vs Lagging Indicators

Classification accuracy is a lagging indicator — you discover a wrong classification after a human catches it or after a downstream error surfaces. The classification confidence distribution is the leading indicator — watch for leftward drift before accuracy drops. If mean confidence on PAS-3 documents drops from 0.93 to 0.87 over three weeks, something changed in the document patterns being uploaded. Investigate before it becomes accuracy degradation.

Weekly prompt review sessions are scheduled from the first week of production operation for the first three months. Not when problems emerge — on a fixed cadence, using the previous week's correction data as input.

---
