![WhatsApp Image 2025-05-18 at 5 57 26 PM](https://github.com/user-attachments/assets/8787335a-0af2-44be-94ac-b5074dcbe26b)
. RESULT AND DISCUSSION
The loT-driven intelligent traffic control system was tested to evaluate its effectiveness
in ambulance detection, response time, and real-time traffic light adjustments. The findings are
detailed below:
1. Accuracy of Ambulance Detection
The system successfully detected ambulances with over 90% accuracy using the YOLO
object detection model.
Even in challenging conditions, such as low lighting and moderate occlusions, the model
was able to recognize emergency vehicles.
False positives occurred when vehicles with similar red or blue light patterns were
misclassified as ambulances, which suggests the need for further refinement in detection
algorithms.
2. Response Time for Traffic Signal Control
Upon detecting an ambulance, the system transmitted signals to NodeMCU within 1-2
seconds, allowing for near-instantaneous traffic light adjustments.
Compared to traditional systems, which require manual traffic signal adjustments or
reliance on GPS-based prioritization, this system significantly reduced response time,
ensuring ambulances could pass through intersections with minimal delay.
The real-time communication between the detection system and NodeMCU proved
effective, although minor signal transmission delays were observed in areas with weak wifi connectivity
3. Impact on Traffic Flow and Emergency Response
The system allowed for seamless ambulance passage by automatically turning
traffic lights green in the ambulance's direction.
Other traffic lanes were kept on red or yellow to prevent congestion buildup.
In highly congested areas, the system still ensured smooth ambulance movement,
although further optimizations integrating AI-based traffic flow management could
enhance performance.
4. Scalability and Adaptability
The system was tested in simulated environments representing different urban layouts
and was found to be adaptable to varying conditions.
Its modular design allows it to be expanded to other emergency vehicles, such as fire
trucks and police vehicles.
The use of IoT components like NodeMCU makes the system easily integrable with
existing smart traffic management infrastructures.
