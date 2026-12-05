# xterm-redux

# Goals
- 
- Make it scriptable, so that I can move away from `urxvt` while keeping the extensions I am used to.


# Rough milestones
- Remove all emulation modes except VT420.
  - Could potentially add others back later, if the experiment works out
- Remove all platform support except the main platforms I care about.
  - Same reasoning as emulation modes. Keep things simple, and we can add things back later (maybe) if things work out.
- Add tests for as much functionality as possible.
  - Unit test anything that can be. Most likely not widely possible without refactoring, which I won't do at this stage.
  - Set up external verification environment for anything not unit-testable. Based on that, we can refactor and gradually increase unit testing.
- Gradually implement each unit-tested function in rust. Keep current build system and link against rust binary.
- At some point where it makes sense, invert the build so that `cargo` builds the application and links against the now-smaller `C` library.
- Add very basic hooks for user-defined code. Still in rust and compiled with the binary.
- Add a scripting engine, most likely Lua and expose the hooks.
- Hope that we get to this point, and have a party in that case.

# Motivation

Essentially all terminals aim for xterm compatibility. `xterm` itself has, objectively, the best xterm compatibility. It is still maintained 
