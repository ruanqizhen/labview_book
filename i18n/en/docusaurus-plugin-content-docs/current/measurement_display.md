# Data Display

In the section on graphical data display covered earlier, we detailed methods for showcasing waveform data in LabVIEW. This section focuses on some specialized approaches for displaying test and measurement data.

## Interrupted Curves

In some applications, you need to plot discontinuous curves with breaks or gaps. For example, if a signal is active from 0 to 1 second, drops out from 1 to 2 seconds, and reappears from 2 to 3 seconds, you want to leave a blank gap in the plot during the inactive interval.

Setting the signal values to `0` during the dropout window is incorrect, as this will draw a horizontal line at $Y = 0$. The proper solution is to insert **NaN (Not-a-Number)** values into the data array. The LabVIEW graph plot engine ignores NaN data points, leaving a clean break in the plotted line.

For example, to display only the positive halves of a sine wave, we can replace all values less than 0 with NaN. The Block Diagram below implements this logic:

![Displaying only the positive parts of the sine curve](../../../../docs/images/image467.png)

Here's the outcome:

![Sine curve showing only the positive parts](../../../../docs/images/image468.png)

This technique is also useful for creating multi-color plots. For example, if you want a sine wave to be red when positive and green when negative, you can pass a 2D array representing two separate plots to the Waveform Graph/Chart: one plot containing the positive data (with negative values replaced by NaN) styled as red, and the other containing the negative data (with positive values replaced by NaN) styled as green. Because the plots are aligned, they appear to the user as a single, dynamically color-changing curve.


## Displaying Large Datasets

High-speed DAQ hardware can produce hundreds of megabytes, even gigabytes, of data in a few minutes. Loading all of it into a Waveform Graph is a poor idea: drawing tens of millions of points takes real time, the UI stutters, and memory pays for the extra copy.

A screen cannot show that much data anyway. On a 4K monitor (3840x2160), a graph control is at most about 3,840 pixels wide, so one curve can resolve at most about 3,840 horizontal positions; a common 1920x1080 screen offers about 1,920. Handing the graph tens of millions of points means most of them land in the same pixel column and paint over each other — pure waste. For performance, pass the graph only about as many points as the display can resolve.

To keep the waveform's shape while doing so, downsample (decimate) the data for display. The beginner's mistake is to take every Nth sample. That is genuinely dangerous: decimation without low-pass filtering causes aliasing, distorts the thumbnail waveform, and can drop a brief glitch or peak-warning spike entirely if it happens to fall between the kept samples. The person watching the graph concludes the signal is clean — the one mistake measurement software must not make.

The correct display decimation is Min-Max decimation: split the raw data into as many buckets as you have pixel columns (about 1,000 buckets for a 1,000-pixel-wide graph), and in each bucket keep the maximum and the minimum. Whatever the zoom level, the true envelope — highest peaks, lowest troughs, and any sudden glitch — stays on screen, while the point count collapses.

Here is the worked example, done the Min-Max way. Suppose the raw data has 100,000 points and the graph offers about 200 pixel columns for plotting (small numbers for readability; the principle is identical with 3,840 buckets on a 4K screen):

1. Points per bucket = 100,000 / 200 = 500. Slice the 1D array into 500-point segments. When the count divides evenly, Reshape Array turns it into a 200-by-500 2D array; otherwise use a For Loop with Array Subset per segment — a shorter final bucket is fine.
2. For each segment, Array Max & Min returns both extremes and their index positions within the segment.
3. Interleave each bucket's minimum and maximum into the result array: 400 points, two per bucket. One detail matters: order the pair by which extreme actually occurred first (compare the two indices from step 2), or the slope you draw may run opposite to the real signal and mislead anyone zooming in. It hardly matters for a quick overview; in a reusable subVI, get the order right.
4. Fix up the time axis. If the data is a Waveform, the new dt is the original dt times 500/2 and t0 is unchanged. With an XY Graph you can compute each output point's true timestamp instead — most accurate, at the cost of carrying an X array.

The screenshot below is from the old version of this example and shows the every-500th-sample approach. Treat it as a counterexample: the thumbnail looks smooth, but any spike narrower than 500 samples may have been sampled away. Redone with Min-Max, the diagram gains only the bucketing and extreme-finding steps, and the displayed envelope visibly thickens — that thickness is the signal's real peak-to-peak range.

![images_2/image75.png](../../../../docs/images_2/image75.png "Decimating data for display (the every-Nth-sample counterexample; see text)")

Displaying large datasets is a major source of sluggish programs, and reading gigabytes from disk only to decimate on the fly is expensive too. If a large data file is opened and displayed often, save a Min-Max thumbnail alongside the raw data (for example, as a separate low-resolution channel group in the same TDMS file; see [Data Storage](measurement_storage)). Full-span views then load the thumbnail instantly instead of parsing the whole file.

A decimated thumbnail preserves the overall shape and peak envelope but loses detail, so when the user zooms into a small interval with the graph's zoom tools, the thumbnail is no longer enough. The program must recompute for the visible window: slice the corresponding raw samples and Min-Max decimate just that slice to the pixel count. The graph's XScale.Range property (or its Value Change event) tells you which interval the user is looking at.

Continuing the example: sampled at 10,000 points per second for 10 seconds, 100,000 points total, graph width 200 pixel columns. The full view uses 200 buckets of 500 points, producing 400 points spanning the same 10 seconds.

Now the user zooms into seconds 3 to 5: raw samples 30,000 to 50,000, 20,000 points. Min-Max again with 200 buckets, now 100 points per bucket, still 400 output points — but each bucket now covers 10 ms instead of 50 ms, and detail emerges. Each further zoom repeats the process until a bucket approaches a single sample, at which point you display raw data directly. Every zoom level reads and processes only the current window; this is exactly how professional waveform viewers stay fluid with gigabyte files.

![Using the zoom tool to view waveform details](../../../../docs/images/image469.png)

## High-Speed Real-Time Visualization

In many real-time testing applications, the system must acquire and display data concurrently. If the sampling rate is relatively low (e.g., under 1 kHz), you can wire data points directly to a **Waveform Chart**, which manages its own history buffer and scrolls automatically.

However, if the DAQ board is sampling at 100 kHz, writing every single sample to a UI chart is impossible. The human eye cannot resolve changes at 100,000 frames per second, and trying to redraw a control at that rate will completely lock the UI thread. To keep the UI responsive, you must separate the acquisition rate from the display rate. For example, while the acquisition thread collects all 100,000 points per second, the UI thread reads the data in batches and updates the chart at a comfortable refresh rate of 10 to 20 Hz (e.g., displaying a downsampled summary of the data).

While decimation works for general monitoring, it loses high-frequency transients. To inspect micro-second details of a signal, you can capture and display a short high-resolution snapshot (e.g., a 1 ms window of raw data) and hold it on the screen for 1 second before capturing the next snapshot. While this lets the operator inspect the signal details, it means the application only visualizes 0.1% of the total stream, ignoring the other 99.9%.

If the signal is periodic (like a sine or square wave), we can stabilize the display using the operating principles of an **Oscilloscope**. By ensuring that each rendering frame starts at the exact same phase of the signal's period, successive frames will overlap perfectly. This eliminates jitter and flickering, making the waveform appear static and clear even at high update rates (e.g., 20 to 30 Hz):

![Oscilloscope operation principle](../../../../docs/images_2/z003.png)

To achieve this, the software must implement a **Trigger** algorithm (such as an analog edge trigger). The algorithm scans the buffer for a specific trigger condition—such as the signal crossing a threshold voltage on a rising edge. Once the trigger point is located, a fixed window of data starting from that index is sliced and plotted.

The figure below shows a basic software oscilloscope that captures and displays audio signals from a PC sound card. The block diagram reads the audio buffer, detects the trigger point using a threshold check, and extracts a slice of the waveform for display:

![Sound card oscilloscope program diagram](../../../../docs/images/image470.png)

The figure below shows the running interface of the sound card oscilloscope. We generate a clean square wave through the computer speakers and capture it using a microphone. Due to acoustic and transducer distortion, the captured signal is deformed, but the periodic waveform remains locked and stable on the graph thanks to the software trigger. Adjusting the square wave's frequency or amplitude immediately updates the display in real-time without flickering:

![Display effect of the sound card oscilloscope](../../../../docs/images/image471.png)


### Detecting and Selecting Plots with the Mouse

In applications displaying multiple curves, users often need to interact with specific plots (e.g., clicking a line to highlight it or display its status). To determine which plot the user clicked, you can use the **Get Plot at Position** method on the Waveform Graph/Chart control. This method takes the mouse coordinates (from a Mouse Down event) and returns the index of the clicked plot, or `-1` if no plot is near the click.

The block diagram below demonstrates this:
The VI initializes by plotting two random curves and listens for a **Mouse Down** event on the graph. When clicked, it calls the **Get Plot at Position** method. If a plot is detected, the program uses the **Active Plot** and **Plot.LineWidth** properties to set its line width to `2` to highlight it, while resetting the other plots to a width of `1`:

![image](../../../../docs/images/image476.png "Program diagram for detecting the clicked curve")

The effect of the program's execution is demonstrated below, where Plot0 has been thickened after selection:

![image](../../../../docs/images/image477.png "Plot0 curve thickened upon selection")

### Time-Frequency Spectrogram Analysis

The **LabVIEW Advanced Signal Processing Toolkit** provides advanced functions for time-series, time-frequency joint analysis (TFJA), and wavelet analysis.

For example, the Short-Time Fourier Transform (STFT) joint time-frequency analysis discussed in [Data Visualization](data_graph#time-frequency-joint-spectrum-analysis) can be performed using the **STFT Spectrogram** Express VI. The toolkit also includes advanced algorithms such as the *Gabor Spectrogram* and *Adaptive Spectrogram*, as well as VIs for spectrogram filtering, allowing you to isolate and reconstruct specific time-frequency components from the signal.

![images/image474.png](../../../../docs/images/image474.png "Calculating the time-frequency spectrogram of a signal using STFT Spectrogram Express VI")

![images/image475.png](../../../../docs/images/image475.png "Configuration dialog of the STFT Spectrogram Express VI")