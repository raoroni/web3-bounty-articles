This is a high-performance Sudoku solver optimized for Python's standard library. It utilizes **Bitmasking** for constraint tracking and the **Minimum Remaining Values (MRV)** heuristic to minimize the search space, ensuring it can solve the 64-grid batch well within the competitive time limits for the `make.fun` bounty.

### Technical Summary

The solver implements the following optimizations:
1.  **Bitmasking**: Instead of sets or list lookups, 9-bit integers track available numbers for each row, column, and 3x3 block. This allows for extremely fast candidate checking using bitwise `&`, `|`, and `~`.
2.  **MRV Heuristic**: In each step of the backtracking algorithm, the solver selects the empty cell with the fewest possible candidates. This "fail-fast" approach prunes the recursion tree significantly.
3.  **Pre-calculated Lookups**: The mapping from a 1D index (0-80) to its corresponding row, column, and box index is pre-calculated to avoid redundant arithmetic during the search.
4.  **I/O Efficiency**: The script reads the entire input at once and uses a buffer for output to minimize system call overhead.

---

### Submission Files

===FILE: main.py===
import sys
import os

def solve_sudoku():
    # Precompute row, col, and box indices for each of the 81 positions
    POS_TO_ROW = [i // 9 for i in range(81)]
    POS_TO_COL = [i % 9 for i in range(81)]
    POS_TO_BOX = [(i // 27) * 3 + (i % 9) // 3 for i in range(81)]
    
    # Precompute bitmask to candidate count for MRV heuristic
    # BIT_COUNT[mask] returns the number of set bits in a 9-bit integer
    BIT_COUNT = [bin(i).count('1') for i in range(512)]

    def solve(grid_list):
        rows = [0] * 9
        cols = [0] * 9
        boxes = [0] * 9
        empty_cells = []

        # Initialize masks and identify empty cells
        for i in range(81):
            val = grid_list[i]
            if val != 0:
                mask = 1 << (val - 1)
                rows[POS_TO_ROW[i]] |= mask
                cols[POS_TO_COL[i]] |= mask
                boxes[POS_TO_BOX[i]] |= mask
            else:
                empty_cells.append(i)

        def backtrack():
            if not empty_cells:
                return True

            # MRV Heuristic: Find the cell with the fewest possibilities
            best_idx = 0
            min_choices = 10
            best_mask = 0
            
            for i, pos in enumerate(empty_cells):
                # Possible numbers are those not in row, col, or box
                forbidden = rows[POS_TO_ROW[pos]] | cols[POS_TO_COL[pos]] | boxes[POS_TO_BOX[pos]]
                possible_mask = 0x1FF & ~forbidden
                count = BIT_COUNT[possible_mask]
                
                if count < min_choices:
                    min_choices = count
                    best_idx = i
                    best_mask = possible_mask
                    if count == 0: return False # Prune
                    if count == 1: break # Optimization: Naked single

            pos = empty_cells.pop(best_idx)
            r, c, b = POS_TO_ROW[pos], POS_TO_COL[pos], POS_TO_BOX[pos]

            # Try candidates
            m = best_mask
            while m:
                # Get the last set bit
                bit = m & -m
                digit = (bit).bit_length()
                
                # Apply choice
                grid_list[pos] = digit
                rows[r] |= bit
                cols[c] |= bit
                boxes[b] |= bit
                
                if backtrack():
                    return True
                
                # Backtrack
                rows[r] &= ~bit
                cols[c] &= ~bit
                boxes[b] &= ~bit
                m &= ~bit

            empty_cells.insert(best_idx, pos)
            return False

        if backtrack():
            return "".join(map(str, grid_list))
        return None

    # Handle File I/O based on the bounty specification
    if len(sys.argv) < 2:
        return

    file_id = sys.argv[1]
    input_path = f"/input/{file_id}.in"
    output_path = f"/output/{file_id}.out"

    if not os.path.exists(input_path):
        return

    with open(input_path, 'r') as f:
        lines = f.read().splitlines()

    if not lines:
        return

    t = int(lines[0])
    results = []

    for i in range(1, t + 1):
        line = lines[i].strip()
        # Convert string to list of ints, handling '.' or '0'
        grid = [int(c) if c in "123456789" else 0 for c in line]
        solved_str = solve(grid)
        if solved_str:
            results.append(solved_str)

    # Ensure output directory exists (standard practice for robust submission)
    os.makedirs(os.path.dirname(output_path), exist_ok=True)
    
    with open(output_path, 'w') as f:
        f.write("\n".join(results) + "\n")

if __name__ == "__main__":
    solve_sudoku()
===END_FILE===

### Pull Request Description (English)

**Title: Optimized Sudoku Solver for 64-Grid Blitz Challenge**

**Overview:**
This PR implements a high-performance Sudoku solver in Python, specifically designed for the `make.fun` Sudoku Blitz competition. The solution is optimized to handle batches of up to 64 grids with minimal CPU time, adhering strictly to the Python standard library constraint.

**Technical Implementation:**
- **Algorithm:** Backtracking search enhanced with the Minimum Remaining Values (MRV) heuristic.
- **Data Structures:** Utilizes bitmasks (9-bit integers) to represent the state of rows, columns, and 3x3 blocks, allowing for near-instantaneous validation of candidate numbers.
- **Performance:** 
    - Pre-calculates index mappings and bit-count tables to reduce overhead inside the recursive loop.
    - Implements "naked single" detection to accelerate the search process.
    - Efficiently handles input parsing for both `.` and `0` placeholders.
- **I/O:** Follows the required `/input/<id>.in` and `/output/<id>.out` file structure.

**How to Test:**
1. Place a sample input file at `/input/test.in` (e.g., the sample provided in the bounty description).
2. Run the script: `python main.py test`.
3. Verify the results in `/output/test.out`.

**Solana Wallet for Reward