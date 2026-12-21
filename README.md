## 1. FSM Type
- **Choice**: Moore Machine.
- **Why**: Outputs (traffic lights) change only based on the active state, which prevents glitches on the road signals.

## 2. State Diagram
[S_MAIN_GREEN] ---> (Timer expired) ---> [S_MAIN_YELLOW]
      ^                                      |
      |                               (Timer expired)
      |                                      v
[S_SIDE_YELLOW] <--- (Timer expired) <--- [S_SIDE_GREEN]

## 3. Two-Road State Table
- **S_MAIN_GREEN**: Main = Green, Side = Red
- **S_MAIN_YELLOW**: Main = Yellow, Side = Red
- **S_SIDE_GREEN**: Main = Red, Side = Green
- **S_SIDE_YELLOW**: Main = Red, Side = Yellow
