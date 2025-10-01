# 🚀 CFS Scheduler Simulation in C++

This project provides a hands-on C++ simulation of the Linux **Completely Fair Scheduler (CFS)**. It's designed to visually demonstrate how CFS achieves fairness by balancing the needs of CPU-hungry processes and I/O-dependent processes.

By running this simulation, you can observe the core mechanics of CFS—`vruntime`, `weights`, and `runqueues`—in action and understand why it's such an effective algorithm for general-purpose operating systems.

-----

## 🧠 The Core Concepts of CFS

At its heart, CFS tries to give every task a fair share of the processor. Instead of fixed time slices, it uses a few key metrics to decide who runs next.

  * **`weight` (Priority):** Every task gets a `weight` based on its priority (nice value). A higher weight means a higher priority.

      * It's calculated using the formula: `weight = 1024 / (priority + 1)`

  * **`vruntime` (Virtual Runtime):** This is the magic ingredient. It's a measure of the "CPU time debt" a task has accumulated. The task with the *lowest* `vruntime` always gets to run next.

      * `vruntime` increases more slowly for high-priority tasks, allowing them to run more often.
      * It's updated with: `vruntime += (execution_time * 1024) / weight`

  * **Runqueue (Min-Heap):** All ready-to-run tasks live in a priority queue, which is structured as a min-heap. This makes it extremely fast (O(1)) to find the task with the smallest `vruntime` at the top.

-----

## ⚙️ The Simulation in Action

The simulation models two fundamental types of processes to showcase how CFS handles different workloads.

### Modeling CPU-Bound Tasks

These are processes that are always ready to compute. They rarely stop to wait for anything.

  * **Behavior:** They run for a short time slice (1ms).
  * **CFS Logic:** After their slice, their `vruntime` is updated, and they are placed back into the runqueue. Higher-priority tasks will naturally have their `vruntime` grow slower, getting them back to the CPU faster.

### Modeling I/O-Bound Tasks

These processes spend most of their time "sleeping" or waiting for an I/O operation (like reading a file or a network request) to complete.

  * **Behavior:** The simulation makes them sleep for a fixed duration (10ms) to mimic an I/O wait.
  * **CFS Logic:** To prevent these tasks from unfairly dominating the CPU after waking up (since their `vruntime` didn't increase while sleeping), CFS applies a **penalty**. Their `vruntime` is increased to account for the time they spent sleeping, ensuring they don't leapfrog genuinely busy tasks.

-----

## 🛠️ How to Run the Simulation

Follow these steps to compile the C++ code, run the simulation, and generate the result plots.

#### 1\. Build the Executable

First, set up your environment and compile the C++ source code using CMake.

```bash
# Clone the repository
git clone <your-repo-url>
cd cfs-scheduler-cpp

# Set up a Python virtual environment (for the plotting script)
python3 -m venv myvenv
source myvenv/bin/activate

# Create a build directory and compile
mkdir -p build
cd build
cmake ..
make
```

#### 2\. Run and Visualize

Now, run the compiled scheduler and use the Python script to plot the results.

```bash
# Run the simulation from the 'build' directory
./cfs-schedular

# Go back to the root directory and generate the plots
cd ..
python3 plot.py
```

## 🖥️ Example Output

```
--- CFS Scheduler Simulation Starting ---
Initial Tasks in Runqueue:
  - Task 1 (CPU_BOUND) | Priority: 1 | CPU Burst: 15ms | VRuntime: 100.0
  - Task 2 (CPU_BOUND) | Priority: 5 | CPU Burst: 20ms | VRuntime: 120.0
  - Task 3 (IO_BOUND)  | Priority: 2 | CPU Burst: 10ms | VRuntime: 110.0
-----------------------------------------

[Time: 1] -> Selecting Task 1 (vruntime: 100.0)
   -> Running CPU_BOUND Task 1 for 1ms.
   -> Remaining Burst: 14ms. New vruntime: 105.3. Re-inserting into runqueue.

[Time: 2] -> Selecting Task 3 (vruntime: 110.0)
   -> IO_BOUND Task 3 is starting I/O wait for 10ms.
   -> Task 3 is now sleeping.

[Time: 3] -> Selecting Task 1 (vruntime: 105.3)
   -> Running CPU_BOUND Task 1 for 1ms.
   -> Remaining Burst: 13ms. New vruntime: 110.6. Re-inserting into runqueue.

[Time: 4] -> Selecting Task 2 (vruntime: 120.0)
   -> Running CPU_BOUND Task 2 for 1ms.
   -> Remaining Burst: 19ms. New vruntime: 128.5. Re-inserting into runqueue.

... (simulation continues) ...

[Time: 12] -> IO_BOUND Task 3 has woken up from I/O wait.
   -> Applying vruntime penalty for sleep time. Old vruntime: 110.0. New vruntime: 165.0.
   -> Re-inserting Task 3 into runqueue.

[Time: 13] -> Selecting Task 1 (vruntime: 131.5)
   -> Running CPU_BOUND Task 1 for 1ms.
   -> Remaining Burst: 8ms. New vruntime: 136.8. Re-inserting into runqueue.

... (simulation continues until all tasks are done) ...

****************************************
* Task 1 has finished.             *
****************************************

...

****************************************
* Task 3 has finished.             *
****************************************

...

****************************************
* Task 2 has finished.             *
****************************************

--- All tasks have completed. Simulation finished. ---
```


For a deeper dive into the theory and implementation details behind this simulation, check out the accompanying blog post:

➡️ **[Dissecting Linux Schedulers & Implementing Our Toy CFS Scheduler Simulation](https://singhdevhub.bearblog.dev/dissecting-linux-schedulers-implementing-our-toy-cfs_scheduler-simulation/)**
