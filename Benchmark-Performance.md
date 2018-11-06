
|  									    |               |               |               | python3.5 tensorflow=1.9.0 keras=2.2.0 | python3.6 tensorflow==1.10.1 keras==2.2.0 | Jupiter A (Arria V@110MHz) | Jupiter X @200MHz |
|---------------------------------------|---------------|---------------|---------------|----------------------------------------|-------------------------------------------|----------------------------|-------------------|
|  									    | TensorRT FP32 | TensorRT FP16 | TensorRT INT8 | Raspberry PI 3 CPU 1.2 GHz             | Intel Core i7 i7-6700 CPU 3.4 GHz         |                            |                   |
|  Inference of 1 image in milliseconds |               |               |               |                                        |                                           |                            |                   |
| Segmentation_320x160                  | 175.3         | 174.9         | 174.0         | 5318.6                                 | 190                                       | 95                         | 56                |
| YOLOv3                                | 50.0          | 28.12         | 19.71         | 1296.4                                 | 50.2                                      | 71                         | 48                |
|                                       |               | 2.4           |               |                                        |                                           |                            |                   |
| **FPS                              ** |               |               |               |                                        |                                           |                            |                   |
| Segmentation_320x160                  | 6             | 6             | 6             | 0.2                                    | 5                                         | 11                         | 18                |
| YOLOv3                                | 20            | 36            | 51            | 0.8                                    | 20                                        | 14                         | 21                |
|                                       |               |               |               |                                        |                                           |                            |                   |
| **Average Board Power W**             |               |               |               | Max power from spec                    | Max power from spec                       |                            |                   |
| Segmentation_320x160                  | 6.7           | 6.7           | 7.8           | 3.6                                    | 65                                        | 7.0                        |                   |
| YOLOv3                                | 6.8           | 6.7           | 7.3           | 3.6                                    | 65                                        | 6.5                        |                   |
|                                       |               |               |               |                                        |                                           |                            |                   |
| **FPS/W**                             |               |               |               |                                        |                                           |                            |                   |
| Segmentation_320x160                  | 0.85          | 0.85          | 0.74          | 0.05                                   | 0.08                                      | 1.50                       | #DIV/0!           |
| YOLOv3                                | 2.96          | 5.34          | 6.90          | 0.21                                   | 0.31                                      | 2.17                       | #DIV/0!           |

