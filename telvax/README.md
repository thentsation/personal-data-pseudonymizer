# Telvax version

The pseudonymizer in Telvax, on the `ner` package (std.onnx, the `telvax-onnx` build).

```sh
optimum-cli export onnx --model dslim/distilbert-NER --task token-classification models/distilbert-ner-int8
tvpm install
NER_MODEL_DIR=models/distilbert-ner-int8 tvpm run main --sample
```

The phones and emails are found by the same regular expressions as the Python. The names and places come from a
BERT model instead of spaCy's, so the two can differ on what is a place: on the sample, `Maple Street` is a place for
this model (spaCy says a facility) and is also masked. The `PERSON` and `GPE` of the Python tests are found.
