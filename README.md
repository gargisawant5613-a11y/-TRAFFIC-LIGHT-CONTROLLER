## 1. FSM Type
- **Choice**: Moore Machine.
- **Why**: Outputs (traffic lights) change only based on the active state, which prevents glitches on the road signals.

## 2. State Diagram
<img width="530" height="958" alt="image" src="https://github.com/user-attachments/assets/cebc3d03-46e2-48e4-bca4-be8c6313b103" />


## 3. Two-Road State Table
- **S_MAIN_GREEN**: Main = Green, Side = Red
- **S_MAIN_YELLOW**: Main = Yellow, Side = Red
- **S_SIDE_GREEN**: Main = Red, Side = Green
- **S_SIDE_YELLOW**: Main = Red, Side = Yellow

## Timer Lengths
- **S_MAIN_GREEN**: 50 clock cycles
- **S_MAIN_YELLOW**: 10 clock cycles
- **S_SIDE_GREEN**: 50 clock cycles
- **S_SIDE_YELLOW**: 10 clock cycles
