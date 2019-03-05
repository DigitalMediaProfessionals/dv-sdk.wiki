Here describes common API among the sample applications.

## Monitor Output / Drawing
These APIs are declared in [`common/include/util_draw.h`](https://github.com/DigitalMediaProfessionals/application/blob/master/common/include/util_draw.h).

The below is an example of monitor output.

```c++
```c++
#include <iostream>
#include <cstdlib>
#include "util_draw.h"

using namespace std;
using namespace dmp;
using namespace util;


int main()
{
    // 1st: Initialize framebuffer
    if (!init_fb()) {
        cerr << "Failed to init FrameBuffer" << endl;
        return -1;
    ]

    // 2nd: Create a COverlayRGB instance and allocate memory.
    uint32_t width = get_screen_width();
    uint32_t height = get_screen_height();
    uint32_t image_w = 256;
    uint32_t image_h = 256
    COverlayRGB overlay(width, height);
    overlay.alloc_mem_overlay(image_w, image_h);

    // 3rd: Drawing to the memory
    // Here the memory is filled with random pixels
    for (uint32_t x = 0; x < image_w; x++) {
        for (uint32_t y = 0; y < image_h; y++) {
            bool s = overlay.set_pixel(x, y, rand(), rand(), rand());
            if (!s) goto fin;
        }    
    }
fin:

    // 4th: draw the drawn to the framebuffer
    uint32_t left_top_x = 10;
    uint32_t left_top_y = 10;
    overlay.print_to_display(left_top_x, left_top_y);

    // 5th: Swap buffers (since framebuffer is double bufferred) and output the drawn to a monitor
    swap_buffer();

    // 6th: Finalization
    shutdown();
}
```

### Utility API
- `bool dmp::util::init_fb()` Initializes framebuffer.
- `void dmp::util::shutdown()` releases resources for framebuffer.
- `bool dmp::util::swap_buffer()` swaps framebuffer which is double-bufferred.
- `uint32_t dmp::util::get_screen_width()` returns a width of framebuffer in a unit of pixel.
- `uint32_t dmp::util::get_screen_height()` returns a height of framebuffer in a unit of pixel.
```

