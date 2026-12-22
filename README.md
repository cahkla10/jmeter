# Apache JMeter Custom Thread Groups Examples

> **Note:** This repository as a sample reference demonstrating how to implement and configure custom JMeter Thread Group plugins (`bzm - Concurrency Thread Group`, `jp@gc - Stepping Thread Group`, and `jp@gc - Ultimate Thread Group`) across different performance testing scenarios.

## Repository Structure

```text
load-test.jmx      # Sample Load Test scenario (e.g., using Concurrency Thread Group)
spike-test.jmx     # Sample Spike Test scenario (e.g., using Ultimate Thread Group)
stress-test.jmx    # Sample Stress Test scenario (e.g., using Stepping Thread Group)
```

* **`load-test.jmx`**: Demonstrates steady-state load testing to evaluate system behavior under expected user concurrency.
* **`spike-test.jmx`**: Demonstrates sudden surges in traffic to observe how the system handles abrupt load spikes and recovers afterward.
* **`stress-test.jmx`**: Demonstrates incremental load increases to identify the system's breaking point and bottlenecks.

---

## Prerequisites

* **Java Development Kit (JDK)** 8 or higher installed and configured in your system `PATH`.
* **Apache JMeter** (version 5.0 or later recommended) and configured in your system `PATH`.

---

## Installation Guide

Before opening or running the `.jmx` files in this repository, you must install the **JMeter Plugins Manager** and the **Custom Thread Groups** plugin bundle (which includes `bzm - Concurrency Thread Group`, `jp@gc - Stepping Thread Group`, and `jp@gc - Ultimate Thread Group`).

### Step 1: Download & Install JMeter Plugins Manager

1. Download the latest `jmeter-plugins-manager-*.jar` file from [**JMeter-Plugins.org**](https://jmeter-plugins.org/).
2. Move the downloaded `.jar` file into your JMeter installation's `lib/ext` directory:
3. Restart Apache JMeter.
4. Verify the installation by navigating to the top menu bar: **Options > Plugins Manager**.

### Step 2: Install the Custom Thread Group Plugins

All three required thread groups are bundled inside a single plugin package called **Custom Thread Groups** (`jpgc-casutg`).

1. Open Apache JMeter and go to **Options > Plugins Manager**.
2. Switch to the **Available Plugins** tab.
3. In the search bar, type `Custom Thread Groups`.
4. Check the box next to **Custom Thread Groups**.
5. Click the **Apply Changes and Restart JMeter** button at the bottom right.

Once JMeter restarts, the following thread groups will be available under **Test Plan > Add > Threads (Users)**:
* **`bzm - Concurrency Thread Group`**
* **`jp@gc - Stepping Thread Group`**
* **`jp@gc - Ultimate Thread Group`**

---

## Running the Sample Test Plans

### Via JMeter GUI (For Viewing & Editing Only)
1. Launch JMeter.
2. Go to **File > Open** and select `load-test.jmx`, `spike-test.jmx`, or `stress-test.jmx`.
3. Inspect the thread group schedules, HTTP samplers, and listeners to see how each plugin is configured.

### Via Command Line / Non-GUI Mode (Recommended for Execution)
To run a test and generate an HTML dashboard report, execute the following command from your JMeter `bin` directory (or anywhere if JMeter is in your `PATH`):

```
jmeter -n -t scenario_name.jmx -l results/scenario_name.jtl -e -o results/html-report
```
