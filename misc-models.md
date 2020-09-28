# albert
Url
```
https://tfhub.dev/tensorflow/albert_lite_base/1
```

Command
```
python -m tf2onnx.convert  --saved-model albert --output albert/albert_lite_base_squadv1_1.onnx --opset 11  --signature_def mlm --tag ''
```