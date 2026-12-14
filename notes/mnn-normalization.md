# Validating ONNX normalization defaults in MNN

[Alibaba MNN #5193](https://github.com/alibaba/MNN/pull/5193) · [Back to profile](https://github.com/Reason07)

## Failure mechanism

When an ONNX model omitted `epsilon`, MNN’s converter supplied `1e-10` for `BatchNormalization` and `InstanceNormalization`. Both operators specify a default of `1e-5`.

The normalization denominator is `sqrt(variance + epsilon)`. As variance approaches zero, the choice of `epsilon` has a larger effect on the output. I updated both conversion paths to use the ONNX default while preserving explicit values.

## Test design

I built six ONNX opset 13 models, one for each combination of operator and attribute setting. I converted every model before and after the change, ran both outputs on the same MNN 3.6.2 CPU runtime on Windows x86-64, and compared the results with the corresponding normalization formulas in NumPy.

## Results

| Operator | Input | Omitted ε, before | Omitted ε, after | Explicit ε, both builds |
| --- | --- | --- | --- | --- |
| BatchNormalization | Zero variance | Fail | Pass | Pass |
| InstanceNormalization | Nearly constant | Fail | Pass | Pass |

The corrected converter passed **all six cases**, up from four. The four controls used explicit values of `1e-5` and `1e-3` for each operator. They passed on both builds, confirming that the fix preserved explicit settings in the tested cases.
