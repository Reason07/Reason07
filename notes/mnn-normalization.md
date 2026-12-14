# When ONNX leaves out epsilon

[Alibaba MNN #5193](https://github.com/alibaba/MNN/pull/5193) · [Back to profile](https://github.com/Reason07)

The converter used `1e-10` where ONNX specifies `1e-5`. On nearly constant inputs, that difference can amplify tiny variations.

I ran **six ONNX models** through both converter builds using the same CPU runtime and checked the outputs against NumPy. Both cases with an omitted `epsilon` went from failing to passing. All four cases with explicit values passed on both builds. [Test results](https://github.com/alibaba/MNN/pull/5193)

| ONNX operator | Input | Omitted ε before | Omitted ε after | Explicit ε on both builds |
| --- | --- | --- | --- | --- |
| BatchNormalization | Zero variance | Fail | Pass | Pass |
| InstanceNormalization | Nearly constant | Fail | Pass | Pass |

For each operator I tested three cases on Windows x86-64 using ONNX opset 13 and the MNN 3.6.2 CPU runtime. I omitted `epsilon` once and set it explicitly to `1e-5` and `1e-3` in the other two cases.
