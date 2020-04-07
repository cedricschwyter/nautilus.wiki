# Getting started

The nautilus-project is a graphics, windowing, sound and physics library with focus to user simplicity. There are various different examples whose source can be found in the `examples` subdirectory of the repository. The library works on a basic concept: The `NautilusCore` object and attachable `NautilusShell` objects.
To create a basic window with your favorite graphics API (OpenGL in the example) create a new derived class from the `NautilusOpenGLShell` (other possibilities include `NautilusVulkanShell`) object and override the required functions `onAttach` and `onRender`: 

    class ExampleShell 
        : public NautilusOpenGLShell {
        using NautilusOpenGLShell::NautilusOpenGLShell;
    public:

        /**
         * Gets executed when the shell is attached to the core
         */
        void onAttach(void) {
            // statements to execute on attachment here
        }

        /**
         * Gets executed at the specified frequency to compute rendering operations
         */
        void onRender(void) {
            // OpenGL rendering statements here
        }

    };

You can then instantiate a `NautilusShell` object from the class implementation you have just written and attach it with optional settings to the `NautilusCore` object:

    NautilusShell*  shell;

    /**
     * Initializes everything
     * @return Returns a nautilus::NautilusStatus status code
     */
    nautilus::NautilusStatus run(void) {
        shell = new ExampleShell();

        shell->setShellContext(NAUTILUS_SHELL_CONTEXT_WINDOWED);
        shell->setShellTitle("Dev Example 1");
        shell->setShellExtent(1280, 720);
        shell->setShellIcon("res/images/icons/nautilus.png");
        NautilusCore::attachShell(shell);

        return nautilus::NAUTILUS_STATUS_OK;
    }

A call to `NautilusCore::terminate()` is required before the program exits, as the thread running the application loop is joined then. Otherwise, the application loop will not even get started and you will not see any window or other visual output. The `NautilusCore`-object is implemented as a singleton, meaning there will only ever be one instance of the class which you never have to instantiate (you can just use the functions defined in the class straight-out-of-the-box):

    /**
     * Cleans allocated resources
     * @return Returns a nautilus::NautilusStatus status code
     */ 
    nautilus::NautilusStatus clean(void) {
        NautilusCore::terminate();
        delete shell;
        return nautilus::NAUTILUS_STATUS_OK;
    }

    /**
     * Main entry point for the application
     */
    int main() {
        run();
        clean();
        return nautilus::NAUTILUS_STATUS_OK;
    }

You can create as many different shell objects and derived classes of it, as long as you always write the necessary function implementations. A `NautilusShell` object essentially represents a window containing a graphics context from the chosen graphics API.

## Linking the library

To use the library in your own C++ project is really simple: The only file you have to manually include in your sourcecode is `#include <nautilus/Nautilus.hpp>`. Put the either self-compiled or pre-compiled binary library file (Windows: `nautilus.lib`, Linux: `libnautilus.a`) in the same folder as your `CMakeLists.txt`. In your `CMakeLists.txt` link against the `nautilus` library target and include the necessary include directories (the `include`-subfolder of the repository):

    include_directories("path/to/include")
    target_link_libraries(myProject nautilus)

## Note

At the time of writing this guide, the `nautilus`-library is still a header-only capable library, meaning you do not have to link the binary library file to the project to make it work as long as you link to the `nautilus`-subfolder as the include directory instead of the dedicated `include` directory. The instructions are here for the potential future case of a non-header-only library.