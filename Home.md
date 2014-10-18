# wlc

Provides high level interface for writing Wayland compositors.

## Public API

Wlc is still young and in development, the public API likely will change around a bit.

```C
// Basic wlc compositor

static bool
view_created(struct wlc_compositor *compositor, struct wlc_view *view, struct wlc_space *space)
{
   printf("compositor (%p) created view (%p) on space (%p)\n", compositor, view, space);
   wlc_view_set_state(view, WLC_BIT_ACTIVATED, true);
   wlc_view_position(view, 20, 20);
   wlc_view_bring_to_front(view);
}

int main(int argc, char *argv[])
{
   static struct wlc_interface interface = {
      .view = {
         .created = view_created,
      },
   };

   if (!wlc_init(argc, argv))
      return EXIT_FAILURE;

   struct wlc_compositor *compositor;
   if (!(compositor = wlc_compositor_new(&interface)))
      return EXIT_FAILURE;

   wlc_compositor_run(compositor):
   wlc_compositor_free(compositor);
}

```

# Data types

* **wlc_compositor**

Structure that holds all the state for other data types for single compositor.
Internally there however is still some global state, so it's not possible to create mutiple compositors at the time of writing.

* **wlc_output**

Surfaces containing rendering context. You can also think these as a monitors.
Each monitor has single output, however output can in theory be anything where views could spawn.
Outputs have rendering context, mode information for clients and active resolution.

* **wlc_space**

Holds views in output. These abstract the common workspace design seen in many window managers.

* **wlc_view**

Also known as windows in other libraries. Surfaces which you can interact, resize and move.

* **wl_list**

This is linked list type from wayland. This type will most likely go away and all the *_link functions as well.

# Interface

The meat of wlc is the wlc_interface struct that you implement to get callbacks for various events which you can then handle.
Callbacks inside wlc_interface struct are namespaced by their intent, for example interface.view.created, would mean that wlc_view was created.
There is also special "request" namespace, that tells you what the client or wlc wants to do, and you can then either perform that action, do something else or nothing. 
If the callback is not in "request" namespace, it means you can't prevent it. Some callbacks may have optional logic depending on return value however, which is documented.

All callbacks are optional, and thus can be leaved NULL if you don't want or need to handle something.

### view.created

New view was created and mapped to the space.
You should perform whatever action you want to happen to new view here.

You may return false here, if allocation or setup for view related data failed. (out of memory)
If false is returned, the view will be destroyed immediately.

### view.destroyed

View that was previously created is now destroyed.
Do your cleanup related to the view here and the relayouting that might happen after.

### view.will_move_to_space

The view will move to the given space.
This request is called before the actual move.
This means the wlc_view_get_space on view returns the space view currently is on.

### view.request.geometry

Wlc or client requests new geometry for view.
Wlc calls this whenever you move or resize the window with mouse.

### view.request.state

Client requests the state to be applied to view.
For example, when client wants fullscreen, it would request WLC_BIT_FULLSCREEN state.

### keyboard.init

Client requested keyboard resource from compositor.
This means view is ready to accept input.
(This might go away, and view.created will be enough.)

### keyboard.key

Key press event, given arguments are key code, leds and modifiers at the time of press and state (pressed, released).
You may return false in the callback to indicate that you don't want to pass the key to client.

(There is currently no keysyms, so the codes are layout independent.)

### pointer.button

Button press event, given arguments are button and state (pressed, released)
You may return false in the callback to indicate that you don't want to pass the button to client.

(This function most likely will be changed to give current keyboard modifier state as well in arguments.)

### pointer.motion

Pointer was moved to the location.

### output.created

New output was created.
This is usually called when monitor is plugged.

You may return false here, if allocation or setup for output related data failed. (out of memory)
If false is returned, the output will be destroyed immediately.

### output.destroyed

Output was destroyed.
This is usually called when monitor is removed.

The views which were on the output, will be moved to previous output or unmapped if no outputs are left.

### output.activated

Active output changed.
The output might be NULL, if there is no outputs left.

### output.resolution

Resolution of output changed.
(This might become a request.)

### space.created

New space was created.

### space.destroyed

Space was destroyed.
(You can't currently destroy spaces.)

### space.activated

Active space changed.
Might be NULL, if there is no outputs left.
Output must always have at least one space.

# Functions

### wlc_init

Init library.
This function must be called before calling anything else.
You should also call this as before anything else (right at main)
as it will lower permissions of setuid/setgid compositor binary.

Doing otherwise might be insecure.
Your binary may need setgid/setuid depending on what backend you use,
and what system libraries are available.

For example libinput needs to be able to open the raw input devices from /dev/input
which in most distros needs setgid to input group.

For drm we need setsid root for drm drop/set master that allows tty switching to work.
(This is not yet handled)

If logind is used the binary does not need setuid/setgid.
(Not yet option)

This also handles some arguments at the time of writing:

--log <file>
  Write log to file.

--shm
  Force EGL clients to fallback to shm.

### wlc_set_log_file

Pass FILE* to where wlc will write output.

### wlc_log / wlc_vlog

Logging utilities.

... snip, will write more later ...

# Internals

Explain here how wlc is constructed internally and the meaning for every data structure.