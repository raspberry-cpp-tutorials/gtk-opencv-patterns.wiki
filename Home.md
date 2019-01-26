# Step 1
Mark these words with fire and iron: *You do not call GUI functions from another thread. You only do that from the main thread(also called gui thread)*. You could do it from another thread but you need to acquire some specific GDK locks first, if I remember correctly.
https://ubuntuforums.org/showthread.php?t=2103045

![Application design with coupled modules](https://raw.githubusercontent.com/raspberry-cpp-tutorials/images/master/gtk-opencv-image-processing-cpp-application-design-coupled-modules.png)

Further reading:
- See an example of multi-threading. Note the use of Glib::Dispatcher: https://developer.gnome.org/gtkmm-tutorial/stable/sec-multithread-example.html.en
- Using a Glib::Dispatcher: https://developer.gnome.org/gtkmm-tutorial/stable/sec-using-glib-dispatcher.html.en

# Step 2 - Loosely coupled modules with event bus

![Loosely coupled modules with event bus](https://raw.githubusercontent.com/raspberry-cpp-tutorials/images/master/gtk-opencv-image-processing-cpp-application-design-loosely-coupled-modules-event-bus.png)

# Step 3 - Loosely coupled modules with execution context

![Loosely coupled modules with execution context](https://raw.githubusercontent.com/raspberry-cpp-tutorials/images/master/gtk-opencv-image-processing-cpp-application-design-loosely-coupled-modules-execution-context.png)

# Event handlers return value
- https://developer.gnome.org/gtkmm-tutorial/stable/sec-xeventsignals.html.en
- *true* if the event has been handled, and nothing is left to do. In this case the event is considered as dealt with.
- *false* if the event has not been handled, or there is still work to do. In this case, the event is transmitted to the parent. 

# Include order
- https://stackoverflow.com/questions/2762568/c-c-include-header-file-order
- https://stackoverflow.com/questions/11639809/should-i-repeat-inclusions-in-cpp-and-h

# Having debug symbols by default

- https://cmake.org/pipermail/cmake/2008-September/023808.html

# You can't just launch a thread and forget about it

The thread variable should not go out of scope while the thread is still running:
- *Terminate called without an active exception*
- https://stackoverflow.com/questions/13999432/stdthread-terminate-called-without-an-active-exception-dont-want-to-joi

# How to build a singleton
- https://stackoverflow.com/questions/9968162/destructor-for-static-fields-singleton-realization

# A class to launch a thread

- https://stackoverflow.com/questions/2938571/how-to-declare-a-function-that-accepts-a-lambda

# To measure elapsed time:
- https://stackoverflow.com/questions/13263277/difference-between-stdsystem-clock-and-stdsteady-clock
- http://www.modernescpp.com/index.php/the-three-clocks
- Windows has a very bad interval resolution: https://stackoverflow.com/questions/16299029/resolution-of-stdchronohigh-resolution-clock-doesnt-correspond-to-measureme

# The thing with M_PI and other math constants:
- https://stackoverflow.com/questions/6563810/m-pi-works-with-math-h-but-not-with-cmath-in-visual-studio