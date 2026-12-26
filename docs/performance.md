# Performance

Measured on the development hardware with a fictional demonstration receipt:

| Metric | Observed result |
| --- | --- |
| AI model | Qwen3-VL 4B Instruct |
| Model storage size | ~3.3 GB |
| First recorded processing time | 252.51 seconds |
| Second recorded processing time | 274.74 seconds |
| Average | ~4.4 minutes per receipt |
| Structured JSON generation | Successful |
| Multiple VAT rate extraction | Successful |
| Mathematical validation | Successful |
| Google Sheets integration | Successful |
| External AI inference API cost | €0 (local inference) |

## Limitations

- Processing time is dominated by local vision-model inference on the available hardware.
- Accuracy across a large and diverse receipt dataset has not yet been established. No accuracy percentage is claimed.

## Optimisation plans

- Image resizing and preprocessing
- Alternative vision model evaluation
- Hardware acceleration where available
- Queue-based receipt processing
- Background execution
- Batch processing improvements
