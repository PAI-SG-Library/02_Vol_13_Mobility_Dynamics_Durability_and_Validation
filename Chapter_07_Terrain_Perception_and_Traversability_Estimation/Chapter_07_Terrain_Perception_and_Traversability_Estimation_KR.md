**Volume 13. Mobility Dynamics Durability and Validation**

# 07. Terrain Perception and Traversability Estimation

## 07.01 Terrain Cues from Camera and LiDAR

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

지형 인식(Terrain Perception)은 자율이동로봇(Autonomous Mobile Robot, AMR)이 지표면에서 안전하고 효율적으로 이동할 수 있는지를 평가하는 데 필요한 환경 정보를 제공한다. 카메라(Camera)와 라이다(LiDAR) 센서는 시각적 외관, 기하학적 구조, 장애물, 지표면의 불연속성 등 주변 지형의 상호 보완적인 특성을 관측한다. 이러한 관측 정보는 로봇이 지면과 물리적으로 상호작용하기 전에 주행 가능성(Traversability)을 추정하기 위한 초기 근거가 된다.

카메라 기반 지형 인식(Camera-Based Terrain Perception)은 시각 정보를 활용하여 지표면의 재질, 질감, 색상, 경계 및 환경 조건을 식별한다. RGB 카메라(RGB Camera)는 외관과 공간적 패턴의 차이를 통해 아스팔트, 콘크리트, 자갈, 잔디, 모래 및 진흙을 구분할 수 있다. 그러나 시각적 유사성이 동일한 기계적 특성을 보장하지는 않는다. 비슷한 색상의 지표면이라도 마찰력(Friction), 강성(Stiffness), 하중 지지 능력(Load-Bearing Capacity)은 크게 다를 수 있기 때문이다.

영상 질감(Image Texture)은 지형의 구성과 표면 불규칙성을 판단하는 데 유용한 지표를 제공한다. 미세하고 반복적인 패턴은 다져진 자갈이나 포장면을 나타낼 수 있으며, 불규칙한 식생 질감은 잔디, 관목 또는 부분적으로 가려진 장애물을 의미할 수 있다. 질감 분석(Texture Analysis)에는 국부 기울기(Local Gradient), 공간 주파수 특성(Spatial Frequency Characteristics), 학습된 시각적 표현(Learned Visual Representations)을 활용할 수 있다. 그러나 조명 변화, 그림자, 모션 블러(Motion Blur), 카메라 노출은 해석의 신뢰성에 상당한 영향을 미칠 수 있다.

카메라 기하학(Camera Geometry)은 원근 관계(Perspective Relationships), 스테레오 비전(Stereo Vision), 깊이 추정(Depth Estimation)을 통해 지형 이해에 기여한다. 스테레오 카메라는 대응하는 영상 특징을 비교하여 깊이를 추정하며, 단안 카메라 시스템(Monocular Camera System)은 움직임이나 학습된 깊이 표현을 활용하여 상대적인 기하학적 구조를 추론할 수 있다. 이러한 방법은 경사면, 함몰부, 돌출 장애물 및 지면 경계를 탐지하는 데 유용하지만, 정확도는 보정 상태, 영상 품질 및 환경 조건에 따라 달라진다.

라이다(LiDAR)는 방출된 레이저 신호를 이용하여 주변 표면까지의 거리를 추정함으로써 직접적인 기하학적 측정값(Geometric Measurements)을 제공한다. 3차원 점군(3D Point Cloud)은 가시적인 질감에 주로 의존하지 않고 지형 고도, 장애물 경계 및 공간적 불연속성을 표현한다. 일반적인 RGB 영상과 비교하면 라이다의 기하학적 측정은 주변 조명의 영향을 상대적으로 적게 받으므로, 조명 조건이 변화하는 실외 환경에서 이동 성능을 평가하는 데 유용하다.

지형 고도(Terrain Elevation)는 라이다 측정값을 일관된 로봇 좌표계(Robot Coordinate System) 또는 세계 좌표계(World Coordinate System)로 변환하여 추정할 수 있다. 지면 점(Ground Points)은 기하학적 분할(Geometric Segmentation), 국부 표면 피팅(Local Surface Fitting), 고도 기반 필터링(Elevation-Based Filtering)을 통해 식별한다. 이렇게 생성된 지형 표현은 국부 경사, 높이 변화 및 표면 연속성을 계산하는 데 활용된다. 정확한 해석을 위해서는 센서 방향, 차량 움직임, 보정 오차 및 측정 불확실성을 고려해야 한다.

국부 지형 경사(Local Terrain Slope)는 구동력 요구량, 중력 하중, 제동 요구조건 및 차량 안정성에 영향을 미치는 중요한 기하학적 단서이다. 라이다로부터 계산된 표면 법선 벡터(Surface Normal Vector)를 이용하면 진행 방향에 대한 종방향 경사(Longitudinal Inclination)와 횡방향 경사(Lateral Inclination)를 추정할 수 있다. 카메라 기반 기하학적 정보도 보완적인 경사 추정값을 제공한다. 그러나 허용 가능한 경사각은 차량의 질량 분포, 바퀴 구성, 타이어 특성 및 확보 가능한 접지력(Traction)에 따라 달라진다.

지형 거칠기(Terrain Roughness)는 특정 공간 영역에서 발생하는 표면 높이의 변화를 나타내며, 잠재적인 진동(Vibration)과 서스펜션 가진(Suspension Excitation)을 판단하는 지표를 제공한다. 점군 측정값을 활용하면 높이 분산(Height Dispersion), 국부 곡률(Local Curvature), 기준 표면과의 편차를 분석할 수 있다. 이러한 해석에서는 공간적 척도(Spatial Scale)를 고려해야 한다. 작은 표면 불규칙성은 대형 바퀴에는 큰 영향을 주지 않을 수 있지만, 서스펜션 이동거리(Suspension Travel)가 제한된 소형 로봇에는 심각한 문제가 될 수 있기 때문이다.

장애물 탐지(Obstacle Detection)는 기하학적 불연속성과 시각적 정보를 결합하여 이동을 방해할 수 있는 물체 또는 지형 요소를 식별한다. 라이다는 계단, 연석, 암석, 도랑 및 돌출 구조물의 치수를 측정할 수 있으며, 카메라는 외관에 관한 맥락 정보를 제공한다. 이러한 관측 결과는 바퀴 직경(Wheel Diameter), 최저지상고(Ground Clearance), 진입각(Approach Angle), 이탈각(Departure Angle), 차체 기하학적 구조(Chassis Geometry)를 기준으로 해석해야 한다.

구멍, 도랑, 급격한 지형 함몰부와 같은 음의 장애물(Negative Obstacles)은 센서 관측 위치에서 표면이 부분적으로 보이지 않을 수 있으므로 특별한 어려움을 발생시킨다. 라이다 반환 신호(LiDAR Returns)는 깊이 불연속성이나 지면 측정값의 결손을 보여줄 수 있으며, 카메라는 질감과 음영을 통해 경계를 식별할 수 있다. 그러나 측정값이 없다는 사실만으로 함몰부의 존재를 확정할 수는 없으므로 불확실성 추정(Uncertainty Estimation)이 필수적이다.

카메라와 라이다 측정값은 기하학적 정합(Geometric Registration)과 시간 동기화(Temporal Synchronization)를 통해 결합할 수 있다. 외부 보정(Extrinsic Calibration)은 센서 사이의 공간적 관계를 설정하며, 카메라 내부 보정(Intrinsic Calibration)은 정확한 영상 투영(Image Projection)을 지원한다. 라이다 점을 카메라 영상에 투영하면 기하학적 측정값과 시각적 특징을 연결할 수 있다. 이러한 센서 융합(Sensor Fusion)을 통해 지형 영역에 공간적 특성과 외관 기반 정보를 함께 부여할 수 있다.

센서 융합의 신뢰성은 차량 이동 중 일관된 좌표 변환(Coordinate Transformation)을 유지하는 능력에 따라 달라진다. 서스펜션 변위(Suspension Displacement), 차체 피치(Pitch), 롤(Roll), 기계적 진동은 지형에 대한 센서의 실제 방향을 변화시킬 수 있다. 움직임 보상(Motion Compensation)과 정확한 타임스탬프 정렬(Timestamp Alignment)은 기하학적 왜곡을 줄여준다. 이러한 요소는 특히 불규칙한 지형을 다양한 속도로 주행하는 실외 로봇에서 중요하다.

센서 장착 위치(Sensor Placement)는 관측 가능한 지형 영역과 잠재적 위험을 얼마나 일찍 탐지할 수 있는지를 결정한다. 높은 위치에 장착된 센서는 넓은 시야를 제공할 수 있으며, 낮은 장착 위치는 가까운 표면의 세부 정보를 관측하는 데 유리할 수 있다. 그러나 낮게 장착된 센서는 식생, 차량 구성요소 및 지형 장애물에 의해 가려질 가능성이 높다. 따라서 센서 구성은 가시성(Visibility), 보호 성능(Protection), 해상도(Resolution), 탐지 거리(Detection Distance) 사이의 균형을 고려해야 한다.

환경 조건(Environmental Conditions)은 시각적 측정과 기하학적 지형 측정 모두에 추가적인 불확실성을 발생시킨다. 비, 안개, 먼지, 눈, 물의 축적은 카메라 대비를 감소시키거나 산란(Scattering)과 감쇠(Attenuation)를 통해 라이다 반환 신호의 품질을 저하시킬 수 있다. 반사 표면은 잘못된 관측값을 생성할 수 있으며, 밀집된 식생은 실제 하중을 지지하는 지면을 가릴 수 있다. 견고한 지형 인식은 센서 성능이 항상 일정하다고 가정하기보다 측정 품질의 저하를 명시적으로 인식해야 한다.

지형의 외관과 기하학적 구조는 주행 가능성을 확정하는 증거가 아니라 이동 성능을 판단하기 위한 근거로 해석해야 한다. 시각적으로 매끄러운 표면이라도 마찰력이 부족할 수 있으며, 거칠어 보이는 지면도 대형 바퀴와 적절한 서스펜션을 갖춘 차량에는 주행 가능한 환경일 수 있다. 카메라와 라이다만으로는 모든 기계적 특성, 특히 지표 아래의 강도(Subsurface Strength), 토양 점착력(Soil Cohesion), 바퀴 침하 저항(Wheel Sinkage Resistance)을 직접 판단할 수 없다.

지형 단서(Terrain Cues)와 이동 성능(Mobility Performance)의 관계는 로봇의 물리적 구성에 따라 달라진다. 바퀴 직경, 타이어 폭, 최저지상고, 서스펜션 이동거리, 바퀴 하중(Wheel Loading), 구동계 성능(Drivetrain Capability)은 관측된 기하학적 요소가 이동에 미치는 영향을 결정한다. 따라서 동일한 지형 측정값이라도 적재하중(Payload) 조건이 다른 4륜, 6륜, 8륜 플랫폼에서는 서로 다른 주행 가능성 평가 결과를 생성할 수 있다.

지형 인식은 차량의 의도된 진행 방향과 주행 속도도 고려해야 한다. 좁은 능선은 종방향으로 접근할 때 통과할 수 있지만, 횡방향으로 가로지를 때는 위험할 수 있다. 마찬가지로 저속에서는 극복할 수 있는 표면 불규칙성이 고속에서는 과도한 충격(Shock)이나 진동을 발생시킬 수 있다. 따라서 방향 의존적 기하학적 특징(Direction-Dependent Geometric Features)은 차량 움직임과 독립적으로 평가한 지형 분류보다 이동 성능 판단에 더 유용한 정보를 제공한다.

공간 표현(Spatial Representations)은 카메라와 라이다 관측값을 후속 주행 가능성 추정에 적합한 형태로 구성한다. 고도 격자(Elevation Grid), 국부 점군 지도(Local Point-Cloud Map), 점유 표현(Occupancy Representation), 지형 특징 계층(Terrain Feature Layer)은 각각 환경의 서로 다른 측면을 보존한다. 각 표현 방식은 기하학적 해상도, 계산 요구량, 메모리 사용량 및 갱신 주기 사이에서 절충 관계를 가진다. 선택한 구조는 차량의 크기와 운용 요구조건을 반영해야 한다.

시간적 통합(Temporal Integration)은 로봇이 이동하면서 서로 다른 관측 위치에서 획득한 정보를 결합하여 지형 인식 성능을 개선한다. 이전에 가려져 있던 영역이 새롭게 관측될 수 있으며, 반복 측정은 개별 센서 오류의 영향을 줄일 수 있다. 그러나 누적 지도(Accumulated Map)는 위치 추정 불확실성(Localization Uncertainty), 이동 물체 및 환경 변화를 고려해야 한다. 이동 위험을 평가할 때 오래된 지형 정보를 최근 관측 정보와 동일한 신뢰도로 취급해서는 안 된다.

인식 불확실성(Perception Uncertainty)은 측정 신뢰도(Measurement Confidence), 관측 밀도(Observation Density), 기하학적 잔차(Geometric Residuals), 센서 방식 사이의 불일치 등을 통해 표현할 수 있다. 라이다 반환 신호가 희박하거나 시각적 질감이 모호하거나 깊이 추정값이 일치하지 않는 영역에는 낮은 신뢰도를 부여해야 한다. 명시적인 불확실성 표현은 후속 시스템이 실제로 위험한 지형과 관측이 충분하지 않은 지형을 구분하도록 지원하며, 근거가 부족한 상황에서 더욱 보수적인 의사결정을 가능하게 한다.

실용적인 지형 인식 파이프라인(Terrain Perception Pipeline)은 센서 데이터 획득(Sensor Acquisition), 보정(Calibration), 동기화(Synchronization), 전처리(Preprocessing)에서 시작하여 시각적 및 기하학적 단서를 추출한다. 생성된 특징은 표면 외관, 고도, 경사, 불연속성 및 관측 품질을 설명한다. 이러한 측정값은 인식 단계에서 모든 후속 의사결정을 수행할 필요 없이 지형 거칠기 분석, 의미론적 분류(Semantic Classification), 학습 기반 주행 가능성 추정(Learning-Based Traversability Estimation), 이동 비용 지도(Mobility Cost Map)의 입력으로 활용된다.

검증(Validation)은 추출된 지형 단서를 독립적으로 측정한 기준 조건(Reference Conditions)과 비교하는 과정이 필요하다. 카메라 분류 결과는 라벨이 부여된 지표면 관측값을 사용하여 평가할 수 있으며, 라이다 기하학적 측정값은 측량된 고도, 알려진 장애물 치수 및 보정된 시험 구조물과 비교할 수 있다. 측정 정확도(Measurement Accuracy)와 반복성(Repeatability)을 평가하기 위해 다양한 조명 조건, 센서 거리, 지형 재질, 차량 자세 및 이동 속도를 포함한 시험이 수행되어야 한다.

카메라와 라이다 기반 지형 인식의 궁극적인 목적은 환경 관측값을 자율 이동에 필요한 물리적으로 의미 있는 정보로 변환하는 것이다. 신뢰할 수 있는 지형 인식은 단순히 물체를 식별하거나 표면을 재구성하는 데 그치지 않고, 지형 기하학, 재질 외관, 가시성 및 불확실성에 관한 측정 가능한 근거를 제공한다. 이러한 관측 정보를 차량 동역학(Vehicle Dynamics) 및 바퀴-지면 역학(Wheel-Ground Mechanics)과 통합하면 지형 인지형 제어(Terrain-Aware Control)와 주행 가능성 추정(Traversability Estimation)을 위한 기반이 구축된다.

## 07.02 IMU and Proprioceptive Terrain Estimation [w/Code]

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

관성측정장치(Inertial Measurement Unit, IMU)와 고유수용성 센서(Proprioceptive Sensor)는 자율이동로봇(Autonomous Mobile Robot, AMR)이 이동 중 지형에 물리적으로 어떻게 반응하는지에 관한 필수 정보를 제공한다. 주로 접촉 이전에 환경 특징을 관측하는 카메라(Camera)와 라이다(LiDAR)와 달리, 이러한 센서는 차량의 움직임과 내부 기계적 반응을 측정한다. 측정 결과는 외부 인식만으로 확인하기 어려운 지형 유발 외란(Terrain-Induced Disturbance), 바퀴-지면 상호작용(Wheel-Ground Interaction), 이동 조건의 변화를 파악하는 데 활용된다.

일반적으로 관성측정장치(IMU)는 3축 가속도계(Three-Axis Accelerometer)와 자이로스코프(Gyroscope)를 결합하여 비중력 가속도를 포함한 비력(Specific Force)과 각속도(Angular Velocity)를 측정한다. 가속도계 출력에는 중력과 동적 운동에 의한 성분이 포함되며, 자이로스코프는 차량 각 축을 중심으로 발생하는 회전 운동을 측정한다. 적절한 필터링(Filtering)과 자세 추정(Orientation Estimation)을 적용하면 지형 상호작용에 따른 차체 피치(Pitch), 롤(Roll), 진동(Vibration), 과도 응답(Transient Response)을 분석할 수 있다.

고유수용성 지형 추정(Proprioceptive Terrain Estimation)은 바퀴 엔코더(Wheel Encoder), 모터 제어기(Motor Controller), 서스펜션 센서(Suspension Sensor), 구동계 감시 시스템(Drivetrain Monitoring System)의 내부 측정값을 활용한다. 이러한 측정값은 로봇이 명령된 움직임과 외부 저항에 어떻게 반응하는지를 설명한다. 바퀴 속도, 모터 전류, 토크 요구량, 서스펜션 변위의 변화는 지면 조건의 변화를 나타낼 수 있다. 이를 정확히 해석하려면 차량 동역학(Vehicle Dynamics), 구동기 특성(Actuator Behavior), 로봇의 운용 상태(Operating State)에 대한 이해가 필요하다.

차량의 피치(Pitch)와 롤(Roll)은 지형 경사와 불균일한 바퀴 지지 상태를 판단하는 데 유용한 근거를 제공한다. 지속적인 피치각(Pitch Angle)은 종방향 경사(Longitudinal Slope)를 나타낼 수 있으며, 지속적인 롤각(Roll Angle)은 횡방향 경사(Lateral Inclination) 또는 비대칭적인 지면 높이를 의미할 수 있다. 그러나 서스펜션 유연성(Suspension Compliance), 가속, 제동, 적재하중 분포가 차량 자세에 영향을 미치므로 차체 방향이 항상 지형 기하학을 직접 나타내는 것은 아니다. 신뢰성 있는 추정을 위해서는 지형 영향과 차량의 동적 반응을 구분해야 한다.

수직 가속도(Vertical Acceleration)는 표면 불규칙성과 지형 유발 진동(Terrain-Induced Vibration)을 식별하는 데 특히 유용하다. 반복적인 가속도 변동은 거친 포장면, 자갈 또는 불균일한 지면을 나타낼 수 있으며, 고립된 최대값은 계단, 암석 또는 표면 불연속성에 의한 충격(Impact)에 대응할 수 있다. 신호 해석에서는 차량 속도, 센서 장착 위치, 서스펜션 특성, 필터링 대역폭(Filtering Bandwidth)을 고려해야 한다. 이러한 요소들이 측정된 진동 진폭에 상당한 영향을 미치기 때문이다.

각속도 측정(Angular Velocity Measurement)은 지형으로 인해 발생하는 차체 움직임에 관한 추가적인 정보를 제공한다. 급격한 피치 각속도(Pitch Rate) 변화는 바퀴가 장애물을 만날 때 발생할 수 있으며, 롤 각속도(Roll Rate)의 교란은 비대칭 접촉 조건을 나타낼 수 있다. 요 각속도(Yaw Rate)의 편차는 불균일한 접지력(Traction) 또는 예상하지 못한 조향 저항(Steering Resistance)을 의미할 수 있다. 각속도와 선형 가속도(Linear Acceleration)를 결합하면 일반적인 차량 조작과 불규칙한 지형 및 바퀴-지면 상호작용으로 발생한 외란을 구분하는 데 도움이 된다.

바퀴 엔코더(Wheel Encoder)는 회전 속도 정보를 제공하며, 이를 추정된 차량 병진 운동(Vehicle Translation)과 비교할 수 있다. 예상 이동량과 관측 이동량의 차이는 종방향 슬립(Longitudinal Slip), 바퀴 공회전(Wheel Spin), 접지력 감소를 나타낼 수 있다. 그러나 엔코더 측정값만으로는 지면에 대한 실제 차량 속도(Ground-Relative Velocity)를 확정할 수 없다. 신뢰할 수 있는 슬립 추정(Slip Estimation)을 위해서는 시각 주행거리계(Visual Odometry), 라이다 주행거리계(LiDAR Odometry), 위성항법시스템(GNSS) 또는 적절하게 검증된 독립적인 속도 추정 방법이 필요하다.

모터 전류(Motor Current)와 추정 구동 토크(Estimated Drive Torque)는 구름 저항(Rolling Resistance)과 지형 하중(Terrain Loading)을 간접적으로 판단하는 근거를 제공한다. 거의 일정한 속도에서 토크 요구량이 증가하면 연약 지반(Soft Soil), 급경사(Steep Inclination), 바퀴 침하(Wheel Sinkage), 기계적 저항(Mechanical Resistance)을 의미할 수 있다. 그러나 모터 전류는 가속, 전달 효율(Transmission Efficiency), 온도, 제어기 동작에도 영향을 받는다. 따라서 전기적 요구량 증가를 지면 조건과 연결하기 전에 알려진 구동계 특성을 보정해야 한다.

서스펜션 변위 측정(Suspension Displacement Measurement)은 바퀴 하중과 국부 지형 고도의 변화를 파악하는 데 활용된다. 선형 위치 센서(Linear Position Sensor), 회전 엔코더(Rotary Encoder), 서스펜션 링크 측정값(Suspension Linkage Measurement)을 통해 차체와 바퀴 조립체 사이의 상대 운동을 추정할 수 있다. 이러한 관측값을 차량 자세 및 서스펜션 기하학(Suspension Geometry)과 결합하면 불균일한 지면 접촉 상태를 분석할 수 있다. 다만 서스펜션 변형량은 스프링 강성(Spring Stiffness), 감쇠(Damping), 동적 하중(Dynamic Loading), 적재하중 분포에도 영향을 받는다.

바퀴 하중 추정(Wheel Load Estimation)은 접촉 조건과 확보 가능한 접지력을 판단하는 데 중요한 정보를 제공한다. 직접적인 하중 센서(Load Sensor) 또는 모델 기반 관측기(Model-Based Observer)를 활용하면 여러 바퀴 사이의 하중 감소(Unloading), 하중 이동(Load Transfer), 불균일한 지지 상태를 식별할 수 있다. 수직하중(Normal Force)이 감소하면 지형 재질이 변하지 않더라도 사용 가능한 접지력이 제한될 수 있다. 다륜 로봇(Multiwheel Robot)에서는 개별 바퀴 하중 추정값을 통해 지형 유발 외란을 해석하고 토크 분배(Torque Distribution) 변경이 필요한 조건을 파악할 수 있다.

내부 센서를 이용한 지형 추정에서는 명령된 차량 동작과 외부에서 유발된 움직임을 구분해야 한다. 정상적인 속도 변화 과정에서 발생하는 가속을 자동으로 지형 거칠기(Terrain Roughness)로 분류해서는 안 되며, 의도적인 조향 중 발생하는 요 운동(Yaw Motion)을 접지력 손실로 해석해서도 안 된다. 모델 기반 잔차 분석(Model-Based Residual Analysis)은 알려진 명령에 따른 예측 차량 응답과 실제 측정 응답을 비교한다. 설명되지 않는 잔차가 크게 발생하면 지형 외란이나 모델에 반영되지 않은 기계적 영향을 의미할 수 있다.

관성 및 고유수용성 측정값에는 잡음(Noise), 바이어스(Bias), 양자화 오차(Quantization Error), 과도 외란(Transient Disturbance)이 포함되므로 신호 전처리(Signal Preprocessing)가 필요하다. 가속도계와 자이로스코프의 바이어스는 자세 및 운동 추정 오차를 발생시킬 수 있으며, 엔코더 해상도(Encoder Resolution)는 저속 측정 정확도를 제한한다. 필터링 방법은 과도한 지연을 발생시키지 않으면서 지형과 관련된 주파수 성분을 보존해야 한다. 보정(Calibration)과 온도 보상(Temperature Compensation)은 다양한 운용 조건에서 측정 일관성을 더욱 향상시킨다.

주파수 영역 분석(Frequency-Domain Analysis)은 지형 유발 진동을 체계적으로 특성화하는 방법을 제공한다. 전력 스펙트럼 밀도(Power Spectral Density, PSD)는 반복적인 표면 특징, 바퀴 회전 또는 서스펜션 공진(Suspension Resonance)과 관련된 주요 가진 주파수(Excitation Frequency)를 나타낼 수 있다. 시간 영역 통계(Time-Domain Statistics)인 가속도 실효값(Root Mean Square Acceleration), 최대 가속도(Peak Acceleration), 저크(Jerk)는 승차 진동의 심각도를 서로 다른 측면에서 설명한다. 단일 지표만으로는 지형 기하학이나 기계적 하중을 완전히 설명할 수 없으므로 이러한 지표를 함께 해석해야 한다.

차량 속도(Vehicle Speed)는 지형 기하학과 측정된 동적 응답(Dynamic Response) 사이의 관계에 큰 영향을 미친다. 동일한 표면 불규칙성이라도 주행 속도에 따라 서로 다른 진동 주파수와 가속도 진폭을 발생시킬 수 있다. 따라서 지형 추정에서는 전진 속도(Forward Velocity)와 관련 차량 매개변수를 활용하여 측정값을 정규화(Normalization)하거나 조건화(Conditioning)해야 한다. 속도 보상이 없으면 빠르게 주행한 매끄러운 표면이 천천히 통과한 거친 표면보다 동적으로 더 심각한 지형으로 판단될 수 있다.

지형 분류(Terrain Classification)는 관성 특징(Inertial Features)에 바퀴 속도, 토크 요구량, 서스펜션 응답을 결합하여 운용 조건을 구분할 수 있다. 예를 들어 중간 수준의 토크 요구량과 함께 진동이 증가하면 단단하지만 불규칙한 지면을 의미할 수 있으며, 이동량이 적은 상태에서 높은 토크 요구량이 나타나면 연약하거나 변형 가능한 지형(Deformable Terrain)을 의미할 수 있다. 그러나 여러 지형 조건이 유사한 내부 센서 응답을 생성할 수 있으므로 이러한 해석은 확률적(Probabilistic)으로 수행되어야 한다.

센서 융합(Sensor Fusion)은 서로 다른 물리적 메커니즘에 반응하는 측정값을 결합하여 지형 추정 성능을 향상시킨다. IMU 신호는 차체 동역학(Body Dynamics)을 나타내고, 바퀴 엔코더는 회전 운동을 설명하며, 모터 측정값은 구동계 하중을 나타내고, 서스펜션 센서는 상대적인 바퀴 움직임을 보여준다. 외부 속도 측정값이나 기하학적 측정값은 추가적인 제약조건(Constraints)을 제공할 수 있다. 최종 추정 구조는 모든 센서 출력을 동일하게 신뢰하기보다 측정 불확실성과 상관관계(Correlations)를 고려해야 한다.

상태 추정(State Estimation) 방법은 이동로봇의 동역학 모델(Dynamic Model)에 지형 관련 변수를 포함할 수 있다. 확장 칼만 필터(Extended Kalman Filter, EKF), 무향 칼만 필터(Unscented Kalman Filter, UKF), 비선형 관측기(Nonlinear Observer)는 자세, 속도, 슬립 및 선택된 외란 매개변수를 추정하는 데 활용될 수 있다. 이러한 방법의 효과는 모델 정확도(Model Accuracy)와 사용 가능한 측정값으로부터 원하는 변수를 관측할 수 있는지에 따라 달라진다. 고유하게 추론할 수 없는 지형 특성에는 근거 없는 수치값을 부여하기보다 불확실성을 유지해야 한다.

접촉 의존적 추정(Contact-Dependent Estimation)은 불균일한 지면에서 운용되는 4륜, 6륜, 8륜 플랫폼에서 특히 중요하다. 개별 바퀴는 동시에 서로 다른 수직하중(Normal Load), 슬립률(Slip Ratio), 장애물 상호작용(Obstacle Interaction)을 경험할 수 있다. 차체 전체의 통합 측정값은 이러한 차이를 감출 수 있으므로 바퀴별 센싱(Wheel-Specific Sensing)이 유용하다. 다륜 추정(Multiwheel Estimation)에서는 서스펜션 결합(Suspension Coupling), 구동계 구조(Drivetrain Architecture), 일부 바퀴가 일시적으로 유효한 지면 접촉을 상실할 가능성을 고려해야 한다.

시간적 관측(Temporal Observation)을 활용하면 로봇은 고립된 외란에만 반응하는 대신 지속적인 지형 특성을 식별할 수 있다. 연속적인 바퀴 접촉 과정에서 반복적으로 획득한 측정값은 일관된 거칠기, 증가한 구름 저항 또는 반복적인 접지력 제한을 나타낼 수 있다. 단시간 충격(Short-Duration Impact)은 지속적인 지형 조건(Sustained Terrain Conditions)과 구분해야 한다. 시간적 필터링(Temporal Filtering)과 이벤트 탐지(Event Detection)는 개별 측정 잡음에 대한 민감도를 줄이면서 의미 있는 상태 변화를 보존하는 데 도움이 된다.

고유수용성 지형 추정(Proprioceptive Terrain Estimation)은 대부분의 측정값이 물리적 상호작용이 발생한 이후에만 확보된다는 본질적인 한계를 가진다. 로봇은 위험 영역에 진입한 이후에야 접지력 감소, 과도한 진동 또는 예상하지 못한 저항을 인식할 수 있다. 따라서 내부 센싱(Internal Sensing)은 예측적 카메라 및 라이다 인식(Predictive Camera and LiDAR Perception)을 대체하기보다 보완해야 한다. 전방 관측(Forward-Looking Observation)과 접촉 기반 피드백(Contact-Based Feedback)을 결합하면 선제적 경로 계획(Anticipatory Planning)과 적응형 이동 제어(Adaptive Mobility Control)를 모두 지원할 수 있다.

검증(Validation)을 위해서는 다양한 지형 유형, 차량 속도, 적재하중 조건 및 서스펜션 구성에 대한 통제된 실험(Controlled Experiment)이 필요하다. 경사, 거칠기, 바퀴 슬립, 접지력 및 지면 저항에 대한 기준 측정값(Reference Measurements)은 추정된 지형 특성을 평가하는 근거를 제공한다. 시험 절차에서는 분류 정확도(Classification Accuracy), 추정 오차(Estimation Error), 탐지 지연시간(Detection Latency), 반복성(Repeatability)을 검토해야 한다. 센서 품질과 기계적 운용 조건이 변화하는 상황에서도 성능을 평가해야 한다.

IMU 및 고유수용성 지형 추정의 핵심적인 공학적 가치(Engineering Value)는 차량의 반응을 실제 이동 조건에 관한 정보로 변환하는 데 있다. 이러한 측정값은 지형, 타이어, 서스펜션, 구동계 및 차체 동역학 사이의 상호작용을 보여준다. 외부 인식(External Perception) 및 차량 모델(Vehicle Model)과 통합하면 더욱 신뢰성 있는 주행 가능성 추정(Traversability Estimation), 지형 적응형 속도 선택(Terrain-Adaptive Speed Selection), 접지력 관리(Traction Management), 자율 이동 성능의 지속적인 개선을 지원할 수 있다.

## 07.03 Terrain Roughness and Obstacle Extraction

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

지형 거칠기(Terrain Roughness)와 장애물 추출(Obstacle Extraction)은 원시 환경 측정값(Raw Environmental Measurements)을 자율이동로봇(Autonomous Mobile Robot, AMR)이 직면하는 물리적 이동 과제를 설명하는 기하학적 특징(Geometric Features)으로 변환한다. 카메라(Camera), 라이다(LiDAR), 깊이 센서(Depth Sensor)는 표면 고도, 불연속성 및 불규칙한 구조에 관한 정보를 제공한다. 이러한 측정값을 처리하면 로봇은 비교적 평탄한 지면과 불균일한 지형을 구분하고 이동 성능, 안정성 또는 안전한 통과를 제한할 수 있는 장애물을 식별할 수 있다.

지형 거칠기(Terrain Roughness)는 국부 기준 표면(Local Reference Surface)에 대한 표면 기하학의 공간적 변화(Spatial Variation)를 나타낸다. 고도 차이(Elevation Difference), 표면 곡률(Surface Curvature), 높이 분산(Height Dispersion), 피팅된 평면(Fitted Plane)으로부터의 편차를 통해 특성화할 수 있다. 거칠기는 척도와 무관한 절대적인 특성이 아니다. 동일한 지형이라도 낮은 해상도에서는 매끄럽게 보이고 높은 해상도에서는 매우 불규칙하게 나타날 수 있기 때문이다. 따라서 적절한 공간 샘플링(Spatial Sampling)은 로봇의 치수와 이동 특성을 반영해야 한다.

점군 전처리(Point-Cloud Preprocessing)는 신뢰할 수 있는 기하학적 특징 추출(Geometric Feature Extraction)의 기반을 구축한다. 원시 라이다 측정값에는 이상치(Outlier), 누락된 반환 신호(Missing Returns), 움직임 왜곡(Motion Distortion), 불균일한 점 밀도(Nonuniform Point Density)가 포함될 수 있다. 필터링(Filtering), 좌표 변환(Coordinate Transformation), 지면 분할(Ground Segmentation), 공간적 다운샘플링(Spatial Downsampling)은 지형 분석 이전에 데이터의 일관성을 향상시킨다. 그러나 측정값을 평활화(Smoothing)하거나 통합하는 과정에서 작지만 중요한 장애물이 사라질 수 있으므로 과도한 필터링은 피해야 한다.

지면 분할(Ground Segmentation)은 주변 지면보다 위로 돌출되거나 아래로 내려간 물체와 지형 표면을 구분한다. 일반적인 접근 방법에는 높이 임계값 처리(Height Thresholding), 국부 평면 피팅(Local Plane Fitting), 영역 확장(Region Growing), 표면 법선 분석(Surface-Normal Analysis)이 포함된다. 이러한 방법은 장애물을 나타낼 수 있는 불연속성을 보존하면서 지면 후보 영역을 식별한다. 단일 전역 평면(Global Plane)만으로는 경사면, 램프, 함몰부 및 불규칙한 실외 지표면을 적절하게 표현할 수 없으므로 성능은 지형의 복잡도에 따라 달라진다.

국부 표면 피팅(Local Surface Fitting)은 지형 불규칙성을 평가하기 위한 기하학적 기준을 제공한다. 최소제곱 피팅(Least-Squares Fitting) 또는 강건 추정 기법(Robust Estimation Techniques)을 사용하여 일정한 주변 영역 내에서 평면이나 곡면을 추정할 수 있다. 측정된 점과 피팅된 표면 사이의 잔차 거리(Residual Distance)는 국부적인 편차를 나타낸다. 큰 잔차는 암석, 바퀴 자국 또는 불균일한 지면을 의미할 수 있지만, 식생, 센서 잡음 및 서로 다른 표면의 측정값이 혼합된 경우에도 유사한 반응이 발생할 수 있다.

고도 지도(Elevation Map)는 지형 측정값을 대표적인 높이 정보를 포함하는 공간 셀(Spatial Cell)로 구성한다. 각 셀에는 평균 고도(Mean Elevation), 최소 및 최대 높이(Minimum and Maximum Height), 분산(Variance), 관측 횟수(Observation Count), 신뢰도(Confidence)를 저장할 수 있다. 이후 인접 셀을 비교하여 급격한 변화나 연속적인 경사를 식별할 수 있다. 격자 해상도(Grid Resolution)는 바퀴 직경(Wheel Diameter), 최저지상고(Ground Clearance), 예상 장애물 크기 및 사용 가능한 계산 자원을 고려하여 선택해야 한다.

높이 변화(Height Variation)는 국부 지형 불규칙성을 직접적으로 측정하는 방법을 제공한다. 특정 영역 내 최대 고도와 최소 고도의 차이는 표면 기복(Surface Relief)을 나타낼 수 있으며, 고도 분산(Elevation Variance)은 측정된 높이의 분포를 설명한다. 이러한 지표는 계산 효율성이 높지만 이상치와 샘플링 밀도(Sampling Density)에 민감하다. 강건 통계(Robust Statistics)와 신뢰도 임계값(Confidence Thresholds)을 활용하면 고립된 잘못된 측정값으로 인해 거칠기가 과장되어 추정되는 현상을 방지할 수 있다.

표면 법선 벡터(Surface Normal Vector)는 국부 지형 영역의 방향을 설명하며 경사와 기하학적 불연속성(Geometric Discontinuity)의 추정을 지원한다. 인접 영역 사이의 법선 방향 변화는 능선(Ridge), 모서리(Edge), 불규칙한 표면 전이(Surface Transition)를 나타낼 수 있다. 법선 추정(Normal Estimation)에는 적절한 주변 영역 크기(Neighborhood Size)가 필요하다. 지나치게 작은 영역은 측정 잡음을 증폭시키고, 지나치게 큰 영역은 좁은 장애물과 국부 지형 특징을 감출 수 있기 때문이다.

곡률 기반 분석(Curvature-Based Analysis)은 단순한 고도 차이를 넘어 지형 형상에 관한 추가 정보를 제공한다. 국부 곡률(Local Curvature)을 이용하면 비교적 평탄한 지면과 볼록한 돌출부(Convex Protrusion), 오목한 함몰부(Concave Depression), 복잡하고 불규칙한 표면을 구분할 수 있다. 이러한 특징은 암석, 바퀴 자국 및 지형 전이 구간을 식별하는 데 유용하다. 그러나 점 밀도가 충분하지 않거나 측정 잡음이 국부 기하학적 구조보다 크게 나타나면 곡률 추정의 신뢰성이 저하된다.

장애물 추출(Obstacle Extraction)은 로봇의 의도된 움직임을 방해할 수 있는 기하학적 구조를 식별한다. 양의 장애물(Positive Obstacle)에는 암석, 연석, 계단 및 돌출 물체가 포함되며, 음의 장애물(Negative Obstacle)에는 구멍, 도랑 및 급격한 낙차가 포함된다. 장애물 탐지에서는 높이, 폭, 깊이, 방향 및 차량과의 거리를 고려해야 한다. 이러한 특성은 공간을 단순히 점유 영역(Occupied Space)과 비점유 영역(Unoccupied Space)으로 구분하는 것보다 이동 성능 평가에 유용하다.

양의 장애물 탐지(Positive Obstacle Detection)는 일반적으로 고도 불연속성(Elevation Discontinuity), 점 군집화(Point Clustering), 기하학적 분할(Geometric Segmentation)에 의존한다. 추정된 지면 표면보다 상당히 높은 위치에 존재하는 측정값을 장애물 후보로 묶을 수 있다. 이후 확보된 관측값을 이용하여 장애물의 치수와 공간적 관계를 추정한다. 그러나 식생, 일시적인 물체 및 불균일한 지형은 모호한 구조를 형성할 수 있으므로 맥락적 해석(Contextual Interpretation)과 불확실성 평가(Uncertainty Assessment)가 필요하다.

음의 장애물 탐지(Negative Obstacle Detection)는 함몰부에서 제한적이거나 누락된 센서 반환 신호가 발생할 수 있으므로 더욱 어렵다. 급격한 고도 감소, 관측 가능한 지면 경계 및 예상 표면 기하학의 불연속성은 구멍이나 도랑의 존재를 판단하는 근거를 제공할 수 있다. 그러나 관측되지 않은 영역을 자동으로 음의 장애물로 분류해서는 안 된다. 센서 가림(Sensor Occlusion), 제한된 관측 각도(Limited Viewing Angle), 반사 표면(Reflective Surface)도 유사한 측정 공백을 발생시킬 수 있기 때문이다.

장애물 경계(Obstacle Boundary)는 기하학적 모서리(Geometric Edge)와 카메라 기반 시각적 특징(Camera-Based Visual Features)을 결합하여 더욱 정밀하게 추정할 수 있다. 영상 기울기(Image Gradient), 의미론적 분할(Semantic Segmentation), 깊이 불연속성(Depth Discontinuity)은 희박한 라이다 측정값만으로 식별하기 어려운 전이 구간을 드러낼 수 있다. 기하학적 정합(Geometric Registration)을 이용하면 시각적 경계를 측정된 공간 좌표와 연결할 수 있다. 이렇게 생성된 표현은 장애물 범위(Obstacle Extent)와 접근 기하학(Approach Geometry)을 더욱 정확하게 추정하도록 지원한다.

지형 거칠기(Terrain Roughness)는 바퀴와 차체의 치수를 기준으로 해석해야 한다. 유효 타이어 변형 범위(Effective Tire Deformation Range)보다 작은 표면 불규칙성은 차량에 제한적인 교란만 발생시킬 수 있지만, 유연성(Compliance)이 부족한 강체 바퀴(Rigid Wheel)에서는 동일한 특징이 중요한 문제가 될 수 있다. 바퀴 직경, 타이어 폭, 서스펜션 이동거리(Suspension Travel), 최저지상고는 기하학적 거칠기가 접촉력(Contact Force), 진동 및 장애물 극복(Obstacle Negotiation)에 미치는 영향을 결정한다.

차량 속도(Vehicle Speed) 역시 지형 거칠기의 실질적인 중요성을 변화시킨다. 반복적인 표면 불규칙성은 공간 파장(Spatial Wavelength)과 전진 속도(Forward Velocity)에 따라 주파수가 달라지는 동적 가진(Dynamic Excitation)을 발생시킨다. 저속에서는 허용 가능한 지형 형상이라도 고속에서는 과도한 진동, 바퀴 하중 감소(Wheel Unloading), 서스펜션 충격(Suspension Impact)을 발생시킬 수 있다. 따라서 기하학적 거칠기 지표는 보편적인 주행 가능성 척도로 취급하기보다 최종적으로 차량 동역학(Vehicle Dynamics)과 연결하여 평가해야 한다.

다륜 플랫폼(Multiwheel Platform)은 여러 바퀴 접촉 경로(Contact Paths)에 걸친 지형 평가가 필요하다. 4륜, 6륜, 8륜 로봇은 동일한 장애물을 통과하면서도 서로 다른 바퀴 고도(Wheel Elevation)와 하중 조건(Loading Conditions)을 경험할 수 있다. 바퀴 주행 궤적(Wheel Track) 사이에 위치한 지형 특징은 특정 차체에는 문제가 없을 수 있지만, 다른 차체에서는 하부 접촉(Underbody Contact)을 발생시킬 수 있다. 따라서 지형 추출은 바퀴 배치(Wheel Placement), 축간거리(Axle Spacing), 차체 지상고(Chassis Clearance)와 관련된 공간적 관계를 보존해야 한다.

다중 척도 지형 분석(Multiscale Terrain Analysis)은 서로 다른 물리적 크기를 가진 지형 특징의 탐지 성능을 향상시킨다. 미세 척도(Fine Scale) 측정은 작은 돌, 표면 이음부(Surface Joint), 국부 거칠기를 포착하며, 더 넓은 주변 영역은 광범위한 경사, 함몰부 및 연속적인 불균일 지형을 드러낸다. 여러 공간 척도(Spatial Scales)를 결합하면 지형 기하학을 더욱 완전하게 설명할 수 있다. 선택된 척도는 타이어 접촉 치수(Tire Contact Dimensions), 축간거리(Wheelbase), 윤거(Track Width), 예상 장애물 크기에 대응해야 한다.

시간적 통합(Temporal Integration)은 연속적인 지형 관측값을 결합하여 기하학적 관측 범위(Geometric Coverage)와 측정 신뢰도를 향상시킨다. 로봇이 이동하면서 이전에 가려졌던 표면이 관측될 수 있으며, 반복 측정은 무작위 잡음(Random Noise)을 줄일 수 있다. 그러나 누적 관측값(Accumulated Observations)을 활용하려면 정확한 위치 추정(Localization), 타임스탬프 정렬(Timestamp Alignment), 움직임 보상(Motion Compensation)이 필요하다. 동적 물체(Dynamic Object)와 변화하는 지형 조건은 오래된 측정값이 현재 지형 표현을 왜곡하지 않도록 신중하게 처리해야 한다.

불확실성 추정(Uncertainty Estimation)은 불완전하고 잡음이 포함된 측정값으로부터 지형 특징을 추출하기 때문에 필수적이다. 점 밀도(Point Density), 측정 분산(Measurement Variance), 관측 기하학(Viewing Geometry), 센서 품질(Sensor Quality)은 추정된 고도와 장애물 치수의 신뢰도에 영향을 미친다. 충분한 근거가 없는 영역은 미확인 상태(Unknown State) 또는 낮은 신뢰도 상태(Low-Confidence State)로 유지해야 한다. 불확실한 영역을 신뢰할 수 있는 평탄 지형으로 취급하면 특히 낙차나 가려진 장애물 주변에서 위험한 경로 계획 가정(Planning Assumptions)이 발생할 수 있다.

실용적인 지형 특징 추출 파이프라인(Terrain Feature Extraction Pipeline)은 보정된 센서 관측값(Calibrated Sensor Observations)을 지면 추정값(Ground Estimates), 고도 표현(Elevation Representations), 거칠기 특징(Roughness Features), 장애물 후보(Obstacle Candidates)로 변환한다. 중간 출력값(Intermediate Outputs)은 공간 좌표, 측정 신뢰도 및 관련 기하학적 속성을 보존해야 한다. 이러한 특징은 이후 지형 분류(Terrain Classification), 주행 가능성 추정(Traversability Estimation), 이동 비용 지도(Mobility Cost Mapping)를 지원할 수 있다. 기하학적 추출과 이동 성능 해석을 분리하면 모듈성(Modularity)이 향상되고 서로 다른 차량 구성이 동일한 환경 관측값을 재사용할 수 있다.

검증(Validation)을 위해서는 추출된 지형 특징을 독립적으로 측정한 기준 기하학(Reference Geometry)과 비교해야 한다. 알려진 장애물 치수(Known Obstacle Dimensions), 측량된 표면 프로파일(Surveyed Surface Profile), 보정된 램프(Calibrated Ramp), 통제된 거칠기 시험 코스(Controlled Roughness Course)는 적절한 기준 조건을 제공한다. 평가에서는 탐지 정확도(Detection Accuracy), 기하학적 추정 오차(Geometric Estimation Error), 오탐률(False-Positive Rate), 미탐지 장애물(Missed Obstacles), 처리 지연시간(Processing Latency)을 검토해야 한다. 시험에는 다양한 센서 거리, 표면 재질, 조명 조건, 차량 속도 및 지형 복잡도가 포함되어야 한다.

지형 거칠기와 장애물 추출의 공학적 목적(Engineering Purpose)은 환경의 기하학적 구조를 이동 성능과 관련된 측정 가능한 특징(Mobility-Relevant Features)으로 변환하는 것이다. 신뢰할 수 있는 추출 과정은 불규칙성과 장애물의 존재 위치뿐만 아니라 치수, 공간적 관계 및 관련 불확실성까지 식별한다. 이러한 특징을 바퀴-지면 역학(Wheel-Ground Mechanics), 서스펜션 동역학(Suspension Dynamics), 차량 기하학(Vehicle Geometry)과 결합하면 물리적 특성을 반영한 주행 가능성 추정(Physically Informed Traversability Estimation)과 지형 인지형 자율주행(Terrain-Aware Autonomous Navigation)을 위한 기반을 제공할 수 있다.

## 07.04 Terrain Semantic and Geometric Classification

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

지형의 의미론적 및 기하학적 분류(Terrain Semantic and Geometric Classification)는 환경 관측값(Environmental Observations)을 표면 재질(Surface Materials), 지형 형상(Terrain Shapes), 이동 성능과 관련된 조건(Mobility-Relevant Conditions)에 대한 구조화된 설명으로 변환한다. 의미론적 분류(Semantic Classification)는 관측된 지형의 유형을 식별하며, 기하학적 분류(Geometric Classification)는 측정 가능한 공간적 특성을 설명한다. 이러한 두 가지 관점을 결합하면 자율이동로봇(Autonomous Mobile Robot, AMR)은 외관이 유사하더라도 주행 과정에서 서로 다른 물리적 문제를 발생시키는 표면을 구분할 수 있다.

의미론적 지형 분류(Semantic Terrain Classification)는 시각적 외관(Visual Appearance), 맥락 정보(Contextual Information), 학습된 표현(Learned Representations)을 활용하여 관측된 지면 영역에 의미 있는 범주를 할당한다. 일반적인 범주에는 아스팔트(Asphalt), 콘크리트(Concrete), 자갈(Gravel), 잔디(Grass), 모래(Sand), 진흙(Mud), 눈(Snow), 식생(Vegetation)이 포함된다. 이러한 레이블(Label)은 환경에 대한 해석 가능한 설명을 제공하지만 접지력(Traction), 지지력(Bearing Capacity), 주행 가능성(Traversability)을 직접적으로 확정하지는 않는다. 따라서 의미론적 범주는 최종적인 이동 성능 평가가 아니라 판단을 위한 근거로 취급해야 한다.

기하학적 지형 분류(Geometric Terrain Classification)는 고도(Elevation), 경사(Inclination), 거칠기(Roughness), 곡률(Curvature), 불연속성(Discontinuity)을 통해 표면 구조를 설명한다. 지형 영역은 측정 가능한 기하학적 특성에 따라 평면(Planar), 경사면(Sloped), 계단형(Stepped), 불균일 지형(Uneven), 볼록 지형(Convex), 함몰 지형(Depressed)으로 분류할 수 있다. 의미론적 레이블과 달리 이러한 분류는 재질의 정체성보다 물리적 형상에 초점을 맞춘다. 이는 장애물 통과 여유(Obstacle Clearance), 차량 안정성(Vehicle Stability), 서스펜션 요구조건(Suspension Demands)을 추정하는 데 필수적인 정보를 제공한다.

카메라 기반 의미론적 분류(Camera-Based Semantic Classification)는 일반적으로 영상 분할(Image Segmentation)을 사용하여 개별 픽셀(Pixel)이나 공간 영역(Spatial Region)에 지형 범주를 할당한다. 전통적인 접근 방법은 색상(Color), 질감(Texture), 수작업 특징(Handcrafted Features)을 활용하며, 학습 기반 방법(Learning-Based Methods)은 합성곱 신경망(Convolutional Neural Network) 또는 트랜스포머 구조(Transformer Architecture)를 통해 특징 표현을 추출한다. 의미론적 분할(Semantic Segmentation)은 상세한 표면 경계를 보존할 수 있지만 그림자, 조명 변화, 움직임 흐림(Motion Blur), 익숙하지 않은 환경 외관에서는 성능이 저하될 수 있다.

라이다 기반 기하학적 분류(LiDAR-Based Geometric Classification)는 3차원 점 분포(Three-Dimensional Point Distribution)를 분석하여 지형 구조를 특성화한다. 국부 평면 피팅(Local Plane Fitting), 표면 법선 추정(Surface-Normal Estimation), 고도 기울기(Elevation Gradient), 곡률 측정(Curvature Measurement)은 평탄한 지면과 불규칙하거나 불연속적인 영역을 구분하는 데 도움이 된다. 점군 분할(Point-Cloud Segmentation)은 램프(Ramp), 제방(Embankment), 돌출 장애물(Raised Obstacle), 함몰부(Depression)를 식별할 수 있다. 분류 신뢰성은 측정 밀도, 센서 관측 방향(Sensor Viewpoint), 기하학적 해상도(Geometric Resolution), 지면 추출 품질(Ground Extraction Quality)에 따라 달라진다.

의미론적 분류와 기하학적 분류는 지형 재질과 지형 형상이 서로 다른 물리적 메커니즘을 통해 이동 성능에 영향을 미치기 때문에 상호 보완적인 정보를 제공한다. 매끄러운 자갈 표면은 기하학적 거칠기가 작더라도 접지력이 불확실할 수 있으며, 거친 콘크리트 표면은 안정적인 마찰력(Friction)을 제공하지만 상당한 진동(Vibration)을 발생시킬 수 있다. 재질의 정체성과 기하학적 특성을 결합하면 어느 한 가지 분류 방법만으로는 얻을 수 없는 더욱 완전한 지형 설명이 가능하다.

계층적 분류 구조(Hierarchical Classification Structure)는 지형 정보를 여러 세부 수준(Levels of Detail)으로 구성할 수 있다. 상위 범주(Broad Classes)는 자연 지반(Natural Ground), 인공 표면(Engineered Surface), 장애물(Obstacle)을 구분하고, 하위 범주(Finer Classes)는 구체적인 재질과 기하학적 조건을 식별할 수 있다. 이러한 구성은 모든 로봇에 동일한 범주를 강제하지 않으면서 서로 다른 운용 요구조건(Operational Requirements)을 지원한다. 분류 해상도(Classification Resolution)는 사용 가능한 센싱 능력(Sensing Capability)과 결과 레이블에 의존하는 이동 의사결정(Mobility Decisions)을 반영해야 한다.

가능한 경우 지형 영역은 개별 측정값이 아니라 공간적 맥락(Spatial Context)을 활용하여 분류해야 한다. 인접 픽셀(Neighboring Pixels), 점군 클러스터(Point-Cloud Clusters), 고도 셀(Elevation Cells)은 연속적인 물리적 표면에 속하는 경우가 많다. 공간적 일관성 기법(Spatial Consistency Methods)은 단편화된 예측(Fragmented Predictions)을 줄이고 고립된 분류 오류(Isolated Classification Errors)를 억제할 수 있다. 그러나 과도한 평활화(Excessive Smoothing)는 안전한 이동에 중요한 좁은 장애물, 작은 표면 전이 구간(Surface Transitions), 위험 경계(Hazardous Boundaries)를 제거할 수 있다.

특징 융합(Feature Fusion)은 카메라의 의미론적 근거(Semantic Evidence)와 라이다 또는 깊이 센서의 기하학적 측정값(Geometric Measurements)을 결합한다. 카메라 관측값은 질감, 색상, 재질 외관(Material Appearance)을 제공하며, 기하학적 센싱(Geometric Sensing)은 고도, 경사, 장애물 치수를 제공한다. 정확한 보정(Calibration)과 동기화(Synchronization)를 통해 이러한 특징을 공통 공간 영역(Common Spatial Regions)에 연결할 수 있다. 결과적으로 생성되는 지형 표현(Terrain Representation)은 표면이 어떤 재질로 보이는지와 물리적으로 어떤 형상을 가지는지를 함께 설명할 수 있다.

지형 분류(Terrain Classification)는 직접 관측할 수 있는 특성과 직접 측정할 수 없는 특성을 구분해야 한다. 시각적 외관은 젖은 토양(Wet Soil)이나 다져진 자갈(Compacted Gravel)을 암시할 수 있지만, 추가적인 근거 없이 지표 아래의 강도(Subsurface Strength), 점착력(Cohesion), 마찰계수(Friction Coefficient)를 신뢰성 있게 결정할 수는 없다. 마찬가지로 기하학적 측정값은 표면 형상을 설명하지만 하중에 따른 변형(Deformation Under Load)을 반드시 나타내지는 않는다. 따라서 분류 시스템은 의미론적 레이블만을 근거로 정밀한 기계적 물성(Mechanical Properties)을 부여하지 않아야 한다.

기하학적 범주(Geometric Categories)는 의미 있는 측정 척도(Measurement Scales)와 차량 요구조건(Vehicle Requirements)을 기준으로 정의해야 한다. 대형 바퀴 플랫폼(Large-Wheel Platform)에서는 무시할 수 있는 높이 불연속성(Height Discontinuity)이 소형 실내 로봇(Small Indoor Robot)에는 치명적인 장애물이 될 수 있다. 마찬가지로 무게중심이 낮은 차량(Low-Center-of-Gravity Vehicle)에 허용되는 경사도 높은 적재물을 탑재한 플랫폼(Tall Payload Platform)의 안정성을 위협할 수 있다. 따라서 분류 임계값(Classification Thresholds)은 보편적으로 고정하기보다 설정 가능하도록 구성해야 한다.

시간적 분류(Temporal Classification)는 로봇이 환경을 이동하면서 수집한 관측값을 통합한다. 반복 측정은 안정적인 지형 영역에 대한 신뢰도를 향상시키고 이전에 가려졌던 특징을 드러낼 수 있다. 시간적 일관성(Temporal Consistency)은 지속적인 지형 특성과 일시적인 센서 인공물(Transient Sensor Artifacts)을 구분하는 데에도 도움이 된다. 그러나 분류 지도(Classification Map)는 환경 변화(Environmental Changes), 이동 물체(Moving Objects), 로봇 위치 추정의 불확실성(Localization Uncertainty)을 수용할 수 있어야 한다.

분류 불확실성(Classification Uncertainty)은 관측값이 불완전하거나 모호한 경우 필수적이다. 카메라는 젖은 아스팔트(Wet Asphalt)를 어두운 토양(Dark Soil)과 혼동할 수 있으며, 희박한 라이다 측정값(Sparse LiDAR Measurements)은 얕은 함몰부(Shallow Depression)와 평탄한 지면을 구분하지 못할 수 있다. 확률분포(Probability Distribution), 신뢰도 추정(Confidence Estimation), 명시적인 미확인 범주(Unknown Category)를 통해 이러한 모호성을 표현할 수 있다. 후속 이동 시스템(Downstream Mobility Systems)은 모든 관측값을 근거 없는 확정적 레이블로 변환하기보다 불확실성을 보존해야 한다.

학습 기반 분류기(Learning-Based Classifier)는 다양한 지형 재질, 기하학적 형상, 조명 조건, 센서 구성을 포함하는 대표성 있는 학습 데이터(Representative Training Data)가 필요하다. 실외 로봇에서는 날씨, 식생, 계절 변화, 지역별 표면 특성이 외관을 변화시킬 수 있으므로 데이터셋 다양성(Dataset Diversity)이 특히 중요하다. 레이블은 일관되게 정의되어야 하며, 학습 절차(Training Procedure)에서는 재질 범주(Material Categories)를 기하학적 특성(Geometric Properties)이나 차량별 주행 가능성 결과(Vehicle-Specific Traversability Outcomes)와 혼동하지 않도록 해야 한다.

도메인 이동(Domain Shift)은 분류기가 학습 데이터와 다른 환경 조건을 접할 때 발생한다. 건조한 자갈(Dry Gravel)로 학습된 모델은 젖은 자갈(Wet Gravel)에서 성능이 저하될 수 있으며, 실내 바닥재(Indoor Flooring)를 대상으로 개발된 시스템은 실외 건설 현장 표면(Outdoor Construction Surfaces)을 잘못 해석할 수 있다. 강건한 분류(Robust Classification)를 위해서는 다양한 운용 도메인(Operational Domains)에 대한 평가와 익숙하지 않은 조건(Unfamiliar Conditions)의 탐지가 필요하다. 모델 신뢰도(Model Confidence)는 보정과 검증 없이 신뢰할 수 있다고 가정해서는 안 된다.

지형 분류는 물리적 접촉 이후의 해석을 개선하기 위해 고유수용성 피드백(Proprioceptive Feedback)을 통합할 수 있다. 바퀴 슬립(Wheel Slip), 모터 토크 요구량(Motor Torque Demand), 서스펜션 변위(Suspension Displacement), 관성 진동(Inertial Vibration)은 차량이 분류된 표면에 실제로 어떻게 반응하는지에 대한 근거를 제공한다. 이러한 측정값은 시각적으로 유사한 영역이라도 서로 다른 이동 특성(Mobility Characteristics)을 가질 수 있음을 보여준다. 접촉 기반 피드백(Contact-Based Feedback)은 관측된 지형 특성과 추론된 기계적 거동(Inferred Mechanical Behavior)의 구분을 유지하면서 외부 분류(External Classification)를 보완해야 한다.

다륜 로봇(Multiwheel Robot)은 개별 바퀴 경로(Wheel Paths)에 따라 지형 범주가 달라질 수 있으므로 추가적인 고려가 필요하다. 6륜 차량(Six-Wheel Vehicle)은 포장도로(Pavement), 자갈, 느슨한 토양(Loose Soil)에 동시에 접촉할 수 있으며, 각 바퀴에서 서로 다른 접지력과 하중 조건(Loading Conditions)이 발생할 수 있다. 차량 전체 점유 영역(Vehicle Footprint)에 단일 분류를 부여하면 이러한 차이가 감춰질 수 있다. 따라서 공간적으로 세분화된 지형 레이블(Spatially Resolved Terrain Labels)은 바퀴별 제어(Wheel-Specific Control)와 접촉 인지형 이동 성능 평가(Contact-Aware Mobility Assessment)에 유용하다.

분류 결과(Classification Outputs)는 의미론적 지도(Semantic Map), 기하학적 특징 계층(Geometric Feature Layers), 통합 지형 표현(Combined Terrain Representations)으로 구성할 수 있다. 각 공간 셀이나 영역에는 재질 레이블(Material Label), 경사 범주(Slope Category), 거칠기 설명자(Roughness Descriptor), 장애물 분류(Obstacle Classification), 신뢰도 값(Confidence Value)을 포함할 수 있다. 이러한 표현은 주행 가능성 추정(Traversability Estimation)과 이동 비용 지도 작성(Mobility Cost Mapping)을 위한 구조화된 입력을 제공한다. 의미론적 속성과 기하학적 속성을 분리하여 유지하면 해석 가능성(Interpretability)이 향상되고 이후 모델 갱신(Model Updates)도 용이해진다.

검증(Validation)에서는 의미론적 분류와 기하학적 분류를 각각 평가한 후, 이동 의사결정(Mobility Decisions)에 대한 통합 기여도를 평가해야 한다. 의미론적 성능(Semantic Performance)은 클래스 정확도(Class Accuracy), 정밀도(Precision), 재현율(Recall), 교집합 대 합집합 비율(Intersection over Union, IoU)을 통해 측정할 수 있다. 기하학적 성능(Geometric Performance)은 측량된 고도(Surveyed Elevations), 알려진 경사(Known Slopes), 측정된 장애물 치수(Measured Obstacle Dimensions)와의 비교가 필요하다. 또한 경계 정확도(Boundary Accuracy), 불확실성 보정(Uncertainty Calibration), 처리 지연시간(Processing Latency), 운용 조건 전반의 강건성(Robustness)을 검토해야 한다.

지형의 의미론적 및 기하학적 분류의 공학적 목표(Engineering Objective)는 환경 인식(Environmental Perception)과 물리적 특성을 반영한 이동 추론(Physically Informed Mobility Reasoning) 사이에 일관된 연결 관계를 구축하는 것이다. 의미론적 레이블은 관측된 표면의 정체성(Surface Identity)을 설명하고, 기하학적 범주는 지형 구조와 잠재적 장애물을 정량화한다. 이들을 통합하면 해석 가능하고 불확실성을 고려한 지형 정보(Interpretable, Uncertainty-Aware Terrain Information)를 제공하여 학습 기반 주행 가능성 추정(Learning-Based Traversability Estimation), 적응형 차량 제어(Adaptive Vehicle Control), 더욱 안전한 자율주행(Safer Autonomous Navigation)을 지원할 수 있다.

## 07.05 Learning Based Traversability Estimation [w/Code]

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

학습 기반 주행 가능성 추정(Learning-Based Traversability Estimation)은 자율이동로봇(Autonomous Mobile Robot, AMR)이 환경 관측값(Environmental Observations)과 차량의 주행 경험(Vehicle Experience)으로부터 학습한 패턴을 활용하여 특정 지형 영역을 안전하고 효율적으로 통과할 수 있는지 예측하도록 한다. 고정된 기하학적 임계값(Fixed Geometric Thresholds)과 달리, 학습된 모델(Learned Model)은 표면 외관(Surface Appearance), 지형 구조(Terrain Structure), 바퀴-지면 상호작용(Wheel-Ground Interaction), 이동 결과(Mobility Outcomes) 사이의 복잡한 관계를 포착할 수 있다. 이러한 예측은 반드시 로봇 구성(Robot Configuration)과 운용 조건(Operating Conditions)에 따라 달라져야 한다.

주행 가능성(Traversability)은 지형 자체에만 내재된 고유한 특성이 아니다. 이는 바퀴 직경(Wheel Diameter), 타이어 구조(Tire Construction), 서스펜션 이동거리(Suspension Travel), 최저지상고(Ground Clearance), 차량 질량(Vehicle Mass), 적재하중(Payload), 사용 가능한 구동 토크(Available Drive Torque)에 따라 달라진다. 대형 6륜 로봇(Large Six-Wheel Robot)이 통과할 수 있는 표면이라도 소형 강체 차체 플랫폼(Small Rigid-Chassis Platform)에는 위험할 수 있다. 따라서 학습 시스템(Learning System)은 보편적인 지형 점수(Universal Terrain Score)를 부여하기보다 이동 성능을 추정할 때 관련 차량 매개변수(Vehicle Parameters)를 포함해야 한다.

지도학습(Supervised Learning) 접근 방법은 지형 관측값과 측정된 이동 결과(Measured Mobility Outcomes)를 쌍으로 구성하여 모델을 학습시킨다. 입력 특징(Input Features)에는 카메라 영상(Camera Images), 라이다 점군(LiDAR Point Clouds), 고도 지도(Elevation Maps), 표면 거칠기(Surface Roughness), 경사(Slope), 의미론적 지형 범주(Semantic Terrain Categories)가 포함될 수 있다. 학습 목표값(Training Targets)은 통과 성공 여부(Successful Traversal), 바퀴 슬립(Wheel Slip), 진동 심각도(Vibration Severity), 에너지 소비(Energy Consumption), 이동 불능 위험(Immobilization Risk)을 나타낼 수 있다. 레이블 정의(Label Definitions)는 의도된 공학적 적용 목적과 일관성을 유지해야 한다.

이진 주행 가능성 분류(Binary Traversability Classification)는 지정된 조건에서 통과 가능한 영역(Passable Regions)과 통과 불가능한 영역(Impassable Regions)을 구분한다. 이 방식은 구현이 비교적 간단하지만 안전한 지형, 통과하기 어려운 지형, 한계에 가까운 지형 사이의 중요한 차이를 감출 수 있다. 대신 연속값 예측 모델(Continuous Prediction Model)은 통과 확률(Traversal Probability), 예상 슬립(Expected Slip), 에너지 요구량(Energy Demand), 동적 하중(Dynamic Loading)을 추정할 수 있다. 이러한 출력값은 후속 이동 의사결정(Mobility Decisions)에 더욱 풍부한 정보를 제공한다.

합성곱 신경망(Convolutional Neural Network, CNN)은 카메라 영상, 깊이 지도(Depth Map), 격자 기반 고도 표현(Grid-Based Elevation Representation)으로부터 지형 특징을 추출할 수 있다. 영상 기반 모델(Image-Based Model)은 재질 외관(Material Appearance)과 시각적 구조(Visual Structure)를 식별하며, 고도 기반 신경망(Elevation-Based Network)은 경사, 장애물, 거칠기와 관련된 공간적 패턴(Spatial Patterns)을 학습한다. 성능은 학습 데이터의 포괄 범위(Training Coverage)와 입력 해상도(Input Resolution)에 따라 달라진다. 전처리(Preprocessing) 과정에서 중요한 기하학적 세부 정보가 제거되면 작지만 위험한 지형 특징을 놓칠 수 있다.

점군 학습 방법(Point-Cloud Learning Methods)은 3차원 지형 측정값을 영상으로 완전히 변환하지 않고 직접 처리한다. 점 기반 신경망(Point-Based Networks), 희소 합성곱 모델(Sparse Convolutional Models), 복셀 표현(Voxel Representations)은 국부 표면 측정값 사이의 기하학적 관계(Geometric Relationships)를 학습할 수 있다. 이러한 방법은 지형 기하학이 이동 성능에 큰 영향을 미치는 불규칙한 실외 환경에서 유용하다. 임베디드 로봇 하드웨어(Embedded Robotic Hardware)에 모델을 배포할 때는 계산 비용(Computational Cost)과 점 밀도(Point Density)를 고려해야 한다.

다중모달 학습(Multimodal Learning)은 시각적 정보(Visual Information), 기하학적 정보(Geometric Information), 고유수용성 정보(Proprioceptive Information)를 결합하여 주행 가능성 예측(Traversability Prediction)을 향상시킨다. 카메라는 표면 외관을 제공하고, 라이다(LiDAR)는 기하학적 구조를 제공하며, 내부 센서(Internal Sensors)는 실제 차량 반응(Actual Vehicle Responses)을 보여준다. 특징 융합(Feature Fusion)은 이러한 측정값을 공통 지형 영역(Common Terrain Regions)과 운용 상태(Operating States)에 연결할 수 있다. 서로 관련이 없는 관측값이 결합되는 것을 방지하려면 정확한 공간 정합(Spatial Registration)과 시간 동기화(Temporal Synchronization)가 필요하다.

자기지도학습(Self-Supervised Learning)은 차량의 주행 경험을 학습 신호(Training Signal)로 활용하여 수동으로 지정한 지형 레이블(Manually Assigned Terrain Labels)에 대한 의존도를 줄인다. 바퀴 슬립, 명령 속도와 실제 달성 속도의 차이(Commanded Versus Achieved Velocity), 모터 토크(Motor Torque), 서스펜션 운동(Suspension Motion), 관성 진동(Inertial Vibration)은 간접적인 지도 정보(Indirect Supervision)를 제공할 수 있다. 로봇은 어떤 시각적 또는 기하학적 패턴이 어려운 주행 조건과 관련되는지 학습할 수 있다. 그러나 속도, 적재하중, 제어기 동작(Controller Behavior)이 이러한 신호에 영향을 미치므로 측정된 결과를 신중하게 해석해야 한다.

학습 데이터(Training Data)는 의도된 운용 영역(Operational Domain) 전반에서 성공적인 이동 조건과 실패한 이동 조건을 모두 대표해야 한다. 관련성이 있는 경우 평탄한 바닥(Smooth Floors), 자갈(Gravel), 잔디(Grass), 진흙(Mud), 경사면(Slopes), 장애물(Obstacles), 서로 다른 표면 유형 사이의 전이 구간(Transitions Between Surface Types)을 포함해야 한다. 데이터 수집(Data Collection)은 속도, 적재하중, 날씨, 타이어 상태(Tire Condition)의 변화도 포괄해야 한다. 그렇지 않으면 모델이 물리적으로 의미 있는 주행 가능성 지표(Traversability Indicators)보다 우연한 상관관계(Incidental Correlations)를 학습할 수 있다.

시뮬레이션(Simulation)은 알려진 지형 기하학(Known Terrain Geometry)과 차량 매개변수를 가진 통제된 지형 시나리오(Controlled Terrain Scenarios)를 생성하여 현장 데이터(Field Data)를 보완할 수 있다. 물리 기반 환경(Physics-Based Environments)에서는 경사, 거칠기, 마찰(Friction), 바퀴 침하(Wheel Sinkage), 장애물 치수(Obstacle Dimensions)를 변화시키면서 예측된 이동 반응(Predicted Mobility Responses)을 기록할 수 있다. 합성 데이터(Synthetic Data)는 드물게 발생하는 조건을 탐색하는 데 특히 유용하다. 그러나 부정확한 접촉 모델(Contact Model)은 잘못된 학습 목표값을 생성할 수 있으므로 시뮬레이션 기반 레이블(Simulation-Generated Labels)을 검증해야 한다.

도메인 적응(Domain Adaptation)은 학습 환경(Training Environment)과 실제 배포 조건(Actual Deployment Conditions) 사이의 차이를 해결한다. 건조한 포장도로(Dry Pavement)에서 학습된 모델은 젖은 표면(Wet Surfaces)에서 신뢰할 수 없는 예측을 생성할 수 있으며, 시뮬레이션된 지형 질감(Simulated Terrain Textures)은 실제 센서 측정값(Real Sensor Measurements)을 정확하게 재현하지 못할 수 있다. 적응 기법(Adaptation Techniques)은 대표적인 현장 관측값(Representative Field Observations)을 활용하여 성능을 개선할 수 있다. 시스템은 학습된 관계가 모든 환경에서 유효하다고 가정하기보다 익숙하지 않은 입력(Unfamiliar Inputs)을 탐지해야 한다.

불확실성 추정(Uncertainty Estimation)은 익숙하지 않거나 충분히 관측되지 않은 조건에서 학습 기반 예측이 부정확할 수 있으므로 필수적이다. 확률적 모델(Probabilistic Models), 앙상블(Ensembles), 보정된 신뢰도 추정(Calibrated Confidence Estimates)은 예측된 주행 가능성의 불확실성을 나타낼 수 있다. 신뢰도가 낮은 영역(Low-Confidence Regions)을 자동으로 안전한 영역으로 취급해서는 안 된다. 운용 제약조건(Operational Constraints)이 허용하는 경우 주행 시스템(Navigation System)은 속도를 줄이거나 추가 관측을 요청하거나 특성이 더 잘 파악된 경로(Better-Characterized Route)를 선택할 수 있다.

모델 검증(Model Validation)은 지형 범주(Terrain Classes), 차량 구성(Vehicle Configurations), 운용 조건(Operating Conditions)에 걸친 독립적인 시험(Independent Testing)이 필요하다. 예측 오류의 결과가 크게 다를 수 있으므로 분류 정확도(Classification Accuracy)만으로는 충분하지 않다. 안전하게 통과할 수 있다는 잘못된 예측(False Predictions of Safe Traversal)은 이동 불능(Immobilization)이나 손상을 초래할 수 있으며, 지나치게 보수적인 예측(Overly Conservative Predictions)은 임무 효율성(Mission Efficiency)을 저하시킨다. 따라서 평가에는 신뢰도 보정(Calibration), 실패 탐지(Failure Detection), 일반화 성능(Generalization), 안전 관련 오류율(Safety-Relevant Error Rates)이 포함되어야 한다.

학습 기반 주행 가능성 추정의 공학적 목표(Engineering Objective)는 환경 인식(Environmental Perception)을 측정 가능한 차량 이동 성능(Measurable Vehicle Mobility Performance)과 연결하는 것이다. 신뢰할 수 있는 모델은 불확실성을 보존하면서 지형 기하학(Terrain Geometry), 재질 외관(Material Appearance), 운용 조건, 물리적 상호작용 근거(Physical Interaction Evidence)를 통합한다. 학습된 예측이 물리적 제약조건(Physical Constraints)과 독립적인 안전 점검(Independent Safety Checks)의 적용을 지속적으로 받는다는 전제하에, 이러한 출력값은 지형 위험 지도(Terrain Risk Maps), 이동 비용 추정(Mobility Cost Estimation), 적응형 속도 선택(Adaptive Speed Selection), 경로 계획(Path Planning)을 지원할 수 있다.

## 07.06 Terrain Risk and Mobility Cost Maps

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

지형 위험 지도(Terrain Risk Map)와 이동 비용 지도(Mobility Cost Map)는 환경 인식(Environmental Perception) 정보를 안전하고 효율적인 자율주행(Autonomous Navigation)을 지원하는 공간적 표현(Spatial Representation)으로 변환한다. 이러한 지도는 지형을 단순히 재질 레이블(Material Label)이나 기하학적 특징(Geometric Feature)으로 설명하는 데 그치지 않고, 서로 다른 영역을 통과할 때 발생할 수 있는 결과를 추정한다. 지형 조건(Terrain Conditions)을 차량 성능(Vehicle Capabilities), 운용 제약조건(Operating Constraints), 임무 목표(Mission Objectives)와 연결함으로써 경로 계획기(Path Planner)가 물리적으로 의미 있는 기준에 따라 대체 경로를 비교할 수 있도록 한다.

지형 위험(Terrain Risk)은 바람직하지 않은 이동 관련 사건(Mobility Events)의 발생 가능성과 잠재적 심각도를 나타낸다. 이러한 사건에는 바퀴 슬립(Wheel Slip), 과도한 진동(Excessive Vibration), 안정성 상실(Loss of Stability), 장애물 충돌(Obstacle Collision), 접지력 부족(Insufficient Traction), 이동 불능(Immobilization)이 포함된다. 위험 추정(Risk Estimation)에서는 사건의 발생 확률(Probability)과 그 결과(Consequences)를 모두 고려해야 한다. 발생 확률이 낮더라도 결과가 심각한 사건은 빈번하게 발생하지만 성능 저하가 경미한 조건보다 더 높은 주의가 필요할 수 있다.

이동 비용(Mobility Cost)은 특정 지형 영역을 통과하는 데 필요한 예상 난이도(Expected Difficulty) 또는 자원 요구량(Resource Demand)을 나타낸다. 비용에는 이동 시간(Travel Time), 에너지 소비(Energy Consumption), 바퀴 슬립, 기계적 하중(Mechanical Loading), 진동 노출(Vibration Exposure), 기동성 감소(Reduced Maneuverability)가 반영될 수 있다. 부정적인 결과에 중점을 두는 위험과 달리 이동 비용은 일반적인 운용상의 불이익(Operational Penalties)을 표현할 수 있다. 높은 구름저항(Rolling Resistance), 반복적인 조향 보정(Steering Corrections), 불리한 지형 기하학(Terrain Geometry)으로 인해 물리적으로 안전한 경로라도 효율성이 낮을 수 있다.

공간 비용 지도(Spatial Cost Map)는 일반적으로 환경을 지형 속성과 예상 통과 비용(Traversal Penalties)을 포함하는 격자 셀(Grid Cell)로 구분한다. 각 셀에는 고도(Elevation), 경사(Slope), 거칠기(Roughness), 의미론적 범주(Semantic Category), 장애물 근접도(Obstacle Proximity), 신뢰도(Confidence), 이동 비용을 저장할 수 있다. 격자 해상도(Grid Resolution)는 차량 점유 영역(Vehicle Footprint)과 관련 장애물 치수(Obstacle Dimensions)에 대응해야 한다. 지나치게 큰 셀은 국부적인 위험을 감추고, 지나치게 작은 격자는 메모리 요구량(Memory Requirements)과 계산 처리 부담(Computational Processing Demands)을 증가시킨다.

위험 값(Risk Values)과 비용 값(Cost Values)은 기하학적 지형 측정값(Geometric Terrain Measurements), 의미론적 분류(Semantic Classifications), 학습 기반 주행 가능성 예측(Learned Traversability Predictions)으로부터 도출할 수 있다. 급경사(Steep Slope)는 전복 위험(Rollover Risk)이나 접지력 위험(Traction Risk)을 증가시킬 수 있으며, 거친 표면(Rough Surface)은 진동과 서스펜션 하중(Suspension Loading)을 증가시킬 수 있다. 연약 지반(Loose Soil)은 바퀴 침하(Wheel Sinkage)와 에너지 요구량에 불확실성을 발생시킬 수 있다. 개별 측정값이 서로 독립적인 위험 요인이 아니라 관련된 물리적 영향을 설명할 수 있으므로 이러한 지표를 결합할 때는 신중한 해석이 필요하다.

실용적인 지도 작성 구조(Mapping Architecture)는 기하학적 제약조건(Geometric Constraints), 예측된 이동 성능(Predicted Mobility Performance), 안전 관련 위험(Safety-Related Risk)을 별도의 계층(Layer)으로 유지한다. 기하학적 계층(Geometric Layer)은 장애물 높이(Obstacle Height), 경사, 통과 여유 공간(Clearance), 표면 불연속성(Surface Discontinuities)을 설명한다. 성능 계층(Performance Layer)은 슬립, 에너지 요구량 또는 예상 주행 속도(Expected Travel Speed)를 추정한다. 위험 계층(Risk Layer)은 불안정성(Instability), 이동 불능, 장비 손상(Equipment Damage)과 관련된 조건을 식별한다. 이러한 구분을 유지하면 해석 가능성(Interpretability)이 향상되고 서로 다른 경로 계획 목표(Planning Objectives)를 지원할 수 있다.

차량별 비용 지도(Vehicle-Specific Cost Mapping)는 동일한 지형이라도 플랫폼에 따라 서로 다른 이동 비용이 발생할 수 있으므로 필수적이다. 바퀴 직경(Wheel Diameter), 타이어 폭(Tire Width), 서스펜션 이동거리(Suspension Travel), 최저지상고(Ground Clearance), 차량 질량(Vehicle Mass), 구동계 성능(Drivetrain Capability)은 통과 난이도(Traversal Difficulty)에 영향을 미친다. 좁은 도랑(Narrow Trench)은 대형 바퀴 로봇(Large-Wheel Robot)에는 문제가 없지만 소형 플랫폼(Smaller Platform)에는 통과 불가능한 장애물이 될 수 있다. 따라서 비용 지도는 임무를 수행하는 차량의 물리적 특성(Physical Characteristics)을 활용하여 생성하거나 조정해야 한다.

다륜 플랫폼(Multiwheel Platform)은 개별 바퀴 경로(Wheel Paths)와 전체 차체 점유 영역(Chassis Footprint)에 걸친 지형 조건을 고려해야 한다. 6륜 로봇(Six-Wheel Robot)은 바퀴가 서로 다른 표면 재질(Surface Materials)에 접촉할 때 불균등한 접지력(Unequal Traction)과 하중 조건(Loading Conditions)을 경험할 수 있다. 국부 장애물(Localized Obstacles)은 바퀴 하중 감소(Wheel Unloading), 차체 접촉(Chassis Contact), 과도한 서스펜션 관절 운동(Excessive Suspension Articulation)을 발생시킬 수 있다. 따라서 차량 점유 영역을 고려한 평가(Footprint-Aware Evaluation)는 개별 격자 셀 값에만 의존하지 않고 바퀴 배치(Wheel Placement), 축간거리(Axle Spacing), 윤거(Track Width), 예측 접촉 조건(Predicted Contact Conditions)을 고려해야 한다.

이동 비용은 정규화된 점수(Normalized Scores) 또는 단위 거리당 에너지(Energy per Distance), 예상 이동 시간(Expected Travel Time), 진동 심각도(Vibration Severity)와 같은 공학적 물리량(Engineering Quantities)으로 표현할 수 있다. 정규화된 점수는 기존 경로 계획기(Conventional Path Planner)와의 통합을 단순화하지만 물리적 의미(Physical Meaning)를 불명확하게 만들 수 있다. 공학적 물리량은 운용 조건 전반에서 더욱 명확한 해석과 비교를 지원한다. 선택된 표현 방식은 지형 특성(Terrain Characteristics), 차량 반응(Vehicle Response), 임무 성능 요구조건(Mission Performance Requirements) 사이의 관계를 보존해야 한다.

여러 비용 요소(Cost Components)를 결합하려면 명시적인 가중치 설정(Weighting)과 정규화(Normalization)가 필요하다. 에너지 효율성(Energy Efficiency), 이동 시간(Travel Duration), 진동 노출, 지형 손상 위험(Terrain Damage Risk)은 서로 상충할 수 있다. 가중 비용 함수(Weighted Cost Function)는 경로 최적화(Route Optimization)를 지원할 수 있지만 부적절한 가중치는 안전하지 않거나 비현실적인 결정을 초래할 수 있다. 따라서 안전 필수 제약조건(Safety-Critical Constraints)은 일반적인 최적화 비용(Optimization Penalties)과 분리하여 낮은 이동 비용이 허용할 수 없는 물리적 위험(Unacceptable Physical Hazards)을 상쇄하지 못하도록 해야 한다.

지형 측정값과 이동 성능 예측은 완전한 경우가 드물기 때문에 불확실성(Uncertainty)을 표현해야 한다. 희박한 라이다 관측값(Sparse LiDAR Observations), 모호한 표면 외관(Ambiguous Surface Appearance), 센서 가림(Sensor Occlusion), 익숙하지 않은 지형 조건(Unfamiliar Terrain Conditions)은 추정된 위험의 신뢰도를 낮출 수 있다. 미확인 영역(Unknown Regions)에 자동으로 낮은 통과 비용(Low Traversal Cost)을 부여해서는 안 된다. 보수적인 비용 부여(Conservative Penalties), 불확실성 인지형 경로 계획(Uncertainty-Aware Planning), 추가 센싱(Additional Sensing)은 로봇이 정보 부족을 안전한 통과의 근거로 잘못 해석하는 것을 방지할 수 있다.

지형 위험 지도는 속도(Speed), 적재하중(Payload), 무게중심 위치(Center-of-Gravity Position), 사용 가능한 접지력(Available Traction)을 포함한 차량 운용 상태(Vehicle Operating State)를 반영해야 한다. 저속에서는 허용 가능한 경사면이라도 급격한 회전(Rapid Turning)이나 제동(Braking) 중에는 위험해질 수 있다. 거친 지형은 고속으로 통과할 때 과도한 동적 하중(Dynamic Loading)을 발생시킬 수 있다. 상태 의존형 위험 추정(State-Dependent Risk Estimation)은 계획된 기동(Planned Maneuver)과 현재 차량 구성(Current Vehicle Configuration)에 따라 동일한 지형 영역에 서로 다른 평가 결과를 부여할 수 있도록 한다.

시간적 갱신(Temporal Updating)은 새로운 관측값이 확보됨에 따라 지도의 유효성(Map Relevance)을 유지한다. 반복적인 센서 측정(Repeated Sensor Measurements)은 고도 추정(Elevation Estimates)을 정교하게 개선하고 새롭게 드러난 장애물을 식별하며 불확실성을 감소시킬 수 있다. 그러나 이동 물체(Moving Objects), 표면 수분 변화(Changing Surface Moisture), 지형 변형(Terrain Deformation)은 이전 평가 결과를 무효화할 수 있다. 지도 작성 시스템(Mapping System)은 관측 데이터의 경과 시간(Observation Age)을 추적하고 이에 따라 신뢰도를 갱신하여 오래된 지형 정보(Outdated Terrain Information)가 현재의 이동 의사결정을 지배하지 않도록 해야 한다.

위험 전파(Risk Propagation)와 공간적 평활화(Spatial Smoothing)는 지도의 일관성(Map Consistency)을 향상시킬 수 있지만 중요한 장애물 경계(Obstacle Boundaries)는 보존해야 한다. 위험한 함몰부(Hazardous Depression)는 차량 점유 영역이 탐지된 특징을 포함하는 셀의 바깥까지 확장되므로 인접 셀에도 영향을 미칠 수 있다. 장애물 팽창(Obstacle Inflation)과 차량 점유 영역 기반 합성곱(Footprint-Based Convolution)은 차량 치수(Vehicle Dimensions)와 위치 추정 불확실성(Localization Uncertainty)을 반영할 수 있다. 그러나 과도한 평활화는 좁은 위험 요소를 감추거나 서로 다른 물리적 특성을 가진 영역을 잘못 병합할 수 있다.

검증(Validation)을 위해서는 예측된 지형 비용과 위험을 측정된 차량 성능(Measured Vehicle Performance)과 비교해야 한다. 통제된 시험(Controlled Tests)에서는 알려진 지형 구간(Known Terrain Sections)에 걸쳐 바퀴 슬립, 에너지 소비, 진동, 통과 시간(Traversal Time), 안정성 여유도(Stability Margins)를 기록할 수 있다. 예측값(Predicted Values)은 서로 다른 속도와 적재하중 조건에서 관측된 결과(Observed Outcomes)와 비교하여 평가해야 한다. 특히 안전하다고 잘못 예측하는 오류(False-Safe Predictions), 불확실성 보정(Uncertainty Calibration), 경로 순위의 일관성(Consistency of Route Rankings)에 주의를 기울여야 한다.

지형 위험 및 이동 비용 지도 작성(Terrain Risk and Mobility Cost Mapping)의 공학적 목표(Engineering Objective)는 물리적 의미와 불확실성을 잃지 않으면서 지형 인식(Terrain Perception)을 실행 가능한 주행 정보(Actionable Navigation Information)로 변환하는 것이다. 효과적인 지도(Effective Maps)는 안전 제약조건(Safety Constraints)과 효율성 비용(Efficiency Penalties)을 구분하고 차량 기하학(Vehicle Geometry), 동역학(Dynamics), 운용 상태에 맞추어 추정값을 조정한다. 이러한 표현은 지형 인지형 경로 계획(Terrain-Aware Path Planning), 적응형 속도 제어(Adaptive Speed Control), 임무 에너지 최적화(Mission Energy Optimization), 신뢰성 있는 자율이동(Reliable Autonomous Mobility)을 위한 기반을 제공한다.

## 07.07 Fleet Terrain Memory and Shared Traversability

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

함대 지형 메모리(Fleet Terrain Memory)는 여러 자율이동로봇(Autonomous Mobile Robot, AMR)이 운용 중 경험한 지형 조건(Terrain Conditions)에 관한 지식을 축적, 보존 및 교환할 수 있도록 한다. 각각의 주행을 독립적인 경험으로 취급하는 대신, 로봇 함대(Robot Fleet)는 표면 기하학(Surface Geometry), 재질 특성(Material Characteristics), 이동 성능(Mobility Performance), 환경 불확실성(Environmental Uncertainty)에 대한 공유 표현(Shared Representation)을 유지할 수 있다. 이러한 집단 정보(Collective Information)는 로봇이 직접적인 물리적 접촉 이전에 어려운 지형 조건을 예측하는 데 도움이 된다.

공유 주행 가능성(Shared Traversability)은 서로 다른 로봇이 특정 지형 영역에서 실제로 어떻게 작동하는지에 대한 관측값을 통합함으로써 기존 지도 작성(Conventional Mapping)의 범위를 확장한다. 로봇은 바퀴 슬립(Wheel Slip), 과도한 진동(Excessive Vibration), 모터 토크 증가(Increased Motor Torque), 장애물 극복 성공(Successful Obstacle Negotiation)을 보고할 수 있다. 이러한 측정값은 시각적 분류(Visual Classification)와 기하학적 분류(Geometric Classification)를 넘어서는 운용 근거(Operational Evidence)를 제공한다. 그러나 기록된 결과는 해당 결과를 발생시킨 차량 구성(Vehicle Configuration) 및 운용 조건(Operating Conditions)과 연결된 상태로 유지되어야 한다.

함대 지형 메모리 시스템(Fleet Terrain Memory System)은 일반적으로 개별 로봇의 국부 관측값(Local Robot Observations)과 지속적으로 유지되는 공유 저장소(Persistent Shared Repository)를 결합한다. 개별 로봇은 탑재 센서(Onboard Sensors)를 사용하여 지형 특징(Terrain Features), 주행 가능성 추정값(Traversability Estimates), 이동 성능 측정값(Mobility Measurements)을 생성한다. 통신이 가능한 경우 관련 정보는 중앙 서버(Central Server) 또는 분산 저장 시스템(Distributed Storage System)으로 전송된다. 공유 저장소는 공간적 위치(Spatial Location), 관측 시간(Observation Time), 차량 식별 정보(Vehicle Identity), 측정 신뢰도(Measurement Confidence)를 기준으로 관측값을 구성한다.

공간 정렬(Spatial Alignment)은 서로 다른 로봇에서 수집한 지형 관측값이 일관된 물리적 위치(Physical Locations)를 참조해야 하므로 기본적으로 중요하다. 전역위성항법시스템(Global Navigation Satellite System, GNSS), 위치 추정 지도(Localization Maps), 시각적 랜드마크(Visual Landmarks), 라이다 정합(LiDAR Registration)은 공통 좌표 기준(Common Coordinate References)을 지원할 수 있다. 위치 추정 오류(Localization Errors)는 지형 위험 요소(Terrain Hazards)가 잘못된 위치에 나타나게 하거나 서로 충돌하는 측정값을 발생시킬 수 있다. 따라서 공유 메모리(Shared Memory)는 완벽한 기하학적 정렬(Geometric Alignment)을 가정하기보다 위치 불확실성(Positioning Uncertainty)을 유지해야 한다.

지형 관측값(Terrain Observations)은 이후의 해석을 지원할 수 있도록 충분한 메타데이터(Metadata)와 함께 저장해야 한다. 유용한 속성에는 센서 유형(Sensor Type), 타임스탬프(Timestamp), 차량 속도(Vehicle Speed), 적재하중(Payload), 바퀴 구성(Wheel Configuration), 타이어 상태(Tire Condition), 환경 조건(Environmental Circumstances)이 포함된다. 높은 슬립(High Slip)이 발생한 사건은 연약 지반(Loose Soil), 급격한 가속(Aggressive Acceleration), 마모된 타이어(Worn Tires)를 반영할 수 있다. 이러한 맥락 정보(Contextual Information)가 없다면 다른 로봇은 해당 관측값을 지형 자체의 고유한 특성(Intrinsic Terrain Property)으로 잘못 해석할 수 있다.

차량 이질성(Vehicle Heterogeneity)은 공유 주행 가능성 추정(Shared Traversability Estimation)에서 중요한 과제를 발생시킨다. 유연한 서스펜션(Compliant Suspension)을 갖춘 대형 6륜 플랫폼(Large Six-Wheel Platform)은 소형 4륜 로봇(Smaller Four-Wheel Robot)이 통과할 수 없는 지형을 통과할 수 있다. 바퀴 직경(Wheel Diameter), 최저지상고(Ground Clearance), 질량(Mass), 구동계 성능(Drivetrain Capability), 안정성 여유도(Stability Margins)의 차이는 이동 결과(Mobility Outcomes)에 영향을 미친다. 따라서 공유 관측값은 플랫폼 사이에서 보편적인 통과 가능 레이블(Universal Passability Labels)을 직접 전달하기보다 차량별 해석(Vehicle-Specific Interpretation)을 지원해야 한다.

공통 지형 표현(Common Terrain Representation)은 환경 특성(Environmental Properties)과 차량 의존적 이동 반응(Vehicle-Dependent Mobility Responses)을 분리할 수 있다. 환경 계층(Environmental Layers)은 고도(Elevation), 경사(Slope), 거칠기(Roughness), 재질 분류(Material Classification), 장애물 기하학(Obstacle Geometry)을 설명한다. 경험 계층(Experience Layers)은 슬립(Slip), 에너지 소비(Energy Consumption), 진동(Vibration), 속도 감소(Speed Reduction), 통과 성공 여부(Traversal Success)를 기록한다. 이러한 분리를 통해 서로 다른 로봇은 환경 측정값을 재사용하면서 각자의 이동 모델(Mobility Models)을 적용하여 예상 성능(Expected Performance)을 예측할 수 있다.

데이터 융합(Data Fusion)은 반복적인 관측값을 결합하여 지형 조건에 대한 더욱 신뢰할 수 있는 추정값을 생성한다. 여러 로봇에서 수집한 측정값은 공간적 관측 범위(Spatial Coverage)를 확장하고 무작위 잡음(Random Noise)을 감소시키며 이전에 관측되지 않았던 장애물을 드러낼 수 있다. 신뢰도 가중 융합(Confidence-Weighted Fusion)은 신뢰할 수 있는 측정값에 더 높은 비중을 부여하면서 관측값 사이의 불일치(Disagreement)를 유지할 수 있다. 서로 충돌하는 보고(Conflicting Reports)는 잘못된 지형 추정값으로 자동 평균화하기보다 추가적인 검토를 유도해야 한다.

시간적 메모리(Temporal Memory)는 지형 조건이 시간에 따라 변화하기 때문에 필요하다. 강우(Rainfall)는 접지력(Traction)을 감소시킬 수 있고, 건설 작업(Construction Activity)은 새로운 장애물을 형성할 수 있으며, 반복적인 차량 통과(Repeated Vehicle Passage)는 연약 지반(Soft Ground)을 변형시킬 수 있다. 따라서 각 관측값에는 시간적 유효성 정보(Temporal Validity Information)와 적절한 신뢰도 감쇠 정책(Confidence Decay Policy)이 포함되어야 한다. 영구적인 기하학적 특징(Permanent Geometric Features)은 장기간 유용할 수 있지만, 수분 상태에 의존하는 주행 가능성 추정값(Moisture-Dependent Traversability Estimates)은 빈번한 재평가가 필요할 수 있다.

함대 학습(Fleet Learning)은 축적된 이동 경험(Accumulated Mobility Experience)을 활용하여 주행 가능성 예측 모델(Traversability Prediction Models)을 개선할 수 있다. 과거 관측값(Historical Observations)은 지형 외관(Terrain Appearance)과 기하학적 구조(Geometry)를 실제 차량 반응(Actual Vehicle Responses)에 연결하는 학습 사례(Training Examples)를 제공한다. 모델은 표면 조건(Surface Conditions), 바퀴 슬립, 에너지 요구량(Energy Demand), 서스펜션 하중(Suspension Loading) 사이에서 반복적으로 나타나는 관계를 학습할 수 있다. 학습 절차(Training Procedures)는 로봇 사이의 차이를 고려해야 하며 차량별 거동(Vehicle-Specific Behavior)을 일반적인 환경 특성(General Environmental Characteristics)과 혼동하지 않아야 한다.

공유 지형 메모리(Shared Terrain Memory)는 로봇이 익숙하지 않은 영역(Unfamiliar Area)에 진입하기 전에 경로 계획(Route Planning)을 지원할 수 있다. 함대 관리 시스템(Fleet Management System)은 반복적인 이동 불능(Immobilization), 과도한 진동, 높은 에너지 소비와 관련된 영역을 식별할 수 있다. 로봇은 이러한 정보를 활용하여 대체 경로(Alternative Routes)를 선택하거나 속도를 줄이거나 추가 관측(Additional Observations)을 요청할 수 있다. 공유 경험(Shared Experience)은 직접적인 센싱(Direct Sensing)만으로 지표 아래의 조건(Subsurface Conditions)이나 숨겨진 이동 성능 한계(Hidden Mobility Limitations)를 파악할 수 없을 때 특히 유용하다.

통신 제약조건(Communication Constraints)은 지형 지식을 교환하는 방식에 영향을 미친다. 원시 카메라 영상(Raw Camera Images)과 라이다 점군(LiDAR Point Clouds)을 지속적으로 전송하면 특히 실외 또는 산업 환경에서 사용 가능한 대역폭(Available Bandwidth)을 초과할 수 있다. 압축된 지형 특징(Compact Terrain Features), 요약된 이동 결과(Summarized Mobility Outcomes), 국부 지도 갱신(Localized Map Updates)은 통신 요구량(Communication Demands)을 줄일 수 있다. 네트워크 연결(Network Connectivity)이 중단되거나 공유 정보가 일시적으로 사용 불가능해지더라도 국부 자율성(Local Autonomy)은 유지되어야 한다.

분산 지형 메모리(Distributed Terrain Memory)에는 동기화(Synchronization), 버전 관리(Version Control), 충돌 해결(Conflict Resolution)을 위한 메커니즘이 필요하다. 서로 다른 로봇은 동일한 지형 영역을 서로 다른 시간이나 조건에서 갱신할 수 있다. 지도 버전(Map Versions)은 관측 출처(Observation Provenance)를 보존하고 새롭게 측정된 변화(Newly Measured Changes)를 위치 추정 오류(Localization Errors)와 구분해야 한다. 일관된 갱신 정책(Consistent Update Policies)은 오래되거나 신뢰성이 낮은 정보가 더 정확한 지형 지식(Terrain Knowledge)을 대체하는 것을 방지하는 데 도움이 된다.

불확실성 관리(Uncertainty Management)는 로봇 사이에서 지식을 전달할 때 필수적이다. 한 로봇의 성공적인 통과(Successful Traversal)가 다른 차량도 동일한 지형을 안전하게 통과할 수 있음을 보장하지는 않으며, 특히 적재하중, 속도 또는 접지 성능(Traction Capability)이 다른 경우 더욱 그렇다. 공유 예측값(Shared Predictions)에는 신뢰도(Confidence), 적용 가능 조건(Applicability Conditions), 관련 차량 매개변수(Vehicle Parameters)가 포함되어야 한다. 익숙하지 않은 지형이나 근거가 충분하지 않은 예측은 검증된 안전 경로(Verified Safe Routes)로 취급하기보다 명시적인 불확실성 상태(Explicit Uncertainty State)로 유지해야 한다.

검증(Validation)에서는 공유 지형 메모리가 실제 함대 이동 성능(Fleet Mobility Performance)을 개선하는지 평가해야 한다. 적절한 성능 지표(Performance Metrics)에는 예측 정확도(Prediction Accuracy), 경로 완료율(Route Completion Rate), 이동 불능 발생 빈도(Immobilization Frequency), 에너지 소비, 지도 최신성(Map Freshness), 통신 오버헤드(Communication Overhead)가 포함된다. 통제된 실험(Controlled Experiments)에서는 국부 관측값만 사용하는 로봇과 공유 지형 지식(Shared Terrain Knowledge)을 사용하는 로봇의 성능을 비교할 수 있다. 또한 잘못된 지식 전달(Incorrect Knowledge Transfer), 오래된 정보(Stale Information), 이질적인 차량 구성(Heterogeneous Vehicle Configurations)을 평가해야 한다.

함대 지형 메모리와 공유 주행 가능성(Fleet Terrain Memory and Shared Traversability)의 공학적 목표(Engineering Objective)는 개별 로봇의 경험(Individual Robot Experiences)을 재사용 가능한 집단 이동 지식(Reusable Collective Mobility Knowledge)으로 변환하는 것이다. 효과적인 시스템은 환경 기하학(Environmental Geometry), 측정된 차량 반응(Measured Vehicle Responses), 관측 맥락(Observation Context), 시간적 관련성(Temporal Relevance), 불확실성(Uncertainty)을 보존한다. 국부 인식(Local Perception)과 축적된 함대 경험(Accumulated Fleet Experience)을 결합함으로써 자율로봇(Autonomous Robots)은 지형 평가(Terrain Assessment)를 개선하고 경로 의사결정(Route Decisions)을 조정하며 이미 알려진 이동 위험(Known Mobility Hazards)에 반복적으로 노출되는 상황을 줄일 수 있다.

## 07.08 Interfaces to Terrain Aware Path Planning

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

지형 인지형 경로 계획 인터페이스(Interfaces to Terrain-Aware Path Planning)는 환경 인식(Environmental Perception), 주행 가능성 추정(Traversability Estimation), 차량 이동 모델(Vehicle Mobility Models)을 주행 알고리즘(Navigation Algorithms)과 연결한다. 이러한 인터페이스의 목적은 지형 관측값(Terrain Observations)을 경로 계획기(Path Planner)가 실현 가능하고 효율적인 경로를 선택하는 데 활용할 수 있는 일관된 정보로 변환하는 것이다. 신뢰할 수 있는 인터페이스(Reliable Interface)는 차량 구성(Vehicle Configuration)과 운용 조건(Operating Conditions)을 고려하면서 기하학적 제약조건(Geometric Constraints), 이동 비용(Mobility Costs), 안전 위험(Safety Risks), 예측 불확실성(Prediction Uncertainty)을 보존해야 한다.

지형 인지형 경로 계획(Terrain-Aware Path Planning)에는 기존의 장애물 회피(Conventional Obstacle Avoidance)보다 더 많은 정보가 필요하다. 특정 영역은 기하학적으로 접근할 수 있더라도 접지력 부족(Insufficient Traction), 과도한 진동(Excessive Vibration), 불안정한 경사면(Unstable Slopes), 높은 에너지 요구량(High Energy Demand)으로 인해 주행에 적합하지 않을 수 있다. 경로 계획 인터페이스(Planning Interface)는 물리적 접근 가능성(Physical Accessibility)과 예상 통과 성능(Expected Traversal Performance)을 구분해야 한다. 이러한 구분을 통해 주행 알고리즘은 위험한 지형을 회피하면서도 통제된 조건에서 통과 가능한 영역을 불필요하게 제외하지 않을 수 있다.

실용적인 인터페이스(Practical Interface)는 일반적으로 고도(Elevation), 경사(Slope), 거칠기(Roughness), 의미론적 분류(Semantic Classification), 주행 가능성 확률(Traversability Probability), 이동 비용을 포함하는 계층형 지형 지도(Layered Terrain Maps)를 제공한다. 각 계층(Layer)은 환경의 서로 다른 측면을 표현하고 특정 경로 계획 의사결정(Planning Decisions)을 지원한다. 지도 메타데이터(Map Metadata)에는 좌표계(Coordinate Frames), 공간 해상도(Spatial Resolution), 관측 타임스탬프(Observation Timestamps), 신뢰도 수준(Confidence Levels)을 정의해야 한다. 일관된 정의는 호환되지 않는 측정값(Incompatible Measurements)이나 오래된 정보(Outdated Information)로 인해 발생하는 경로 계획 오류(Planning Errors)를 방지한다.

전역 경로 계획기(Global Path Planner)는 비교적 긴 거리에 걸쳐 대체 경로(Alternative Routes)를 평가하기 위해 지형 정보를 활용한다. 격자 기반 탐색 알고리즘(Grid-Based Search Algorithms), 그래프 경로 계획기(Graph Planners), 샘플링 기반 방법(Sampling-Based Methods)은 지형 의존적 통과 비용(Terrain-Dependent Traversal Costs)을 경로 선택(Route Selection)에 반영할 수 있다. 안정적인 지반(Stable Ground)을 통과하는 긴 경로가 급경사(Steep Slopes)나 변형 가능한 토양(Deformable Soil)을 포함하는 짧은 경로보다 유리할 수 있다. 전역 경로 계획(Global Planning)은 불완전한 지형 관측 범위(Incomplete Terrain Coverage)와 미탐사 영역(Unexplored Regions)의 불확실성도 고려해야 한다.

국부 경로 계획기(Local Path Planner)는 더 짧은 예측 구간(Planning Horizon)에서 작동하며 즉각적인 지형 조건(Immediate Terrain Conditions)에 대응한다. 주변 장애물(Nearby Obstacles), 표면 불규칙성(Surface Irregularities), 차량 운동 제약조건(Vehicle Motion Constraints), 새롭게 탐지된 위험 요소(Newly Detected Hazards)를 평가한다. 지형 인지형 국부 경로 계획(Terrain-Aware Local Planning)은 슬립(Slip)이나 과도한 차체 운동(Excessive Chassis Motion)을 줄이기 위해 조향(Steering), 속도(Speed), 궤적 형상(Trajectory Shape)을 조정할 수 있다. 이러한 의사결정은 충돌 회피(Collision Avoidance)와 차량 안정성(Vehicle Stability)을 우선하면서 전역 경로 목표(Global Route Objectives)와 일관성을 유지해야 한다.

지형 인식과 경로 계획 사이의 인터페이스는 이산적 제약조건(Discrete Constraints)과 연속적인 성능 추정값(Continuous Performance Estimates)을 모두 지원해야 한다. 이산적 제약조건은 진입 금지 영역(Prohibited Regions), 부족한 통과 여유 공간(Insufficient Clearance), 차량의 장애물 등반 능력(Vehicle Climbing Capability)을 초과하는 장애물을 식별한다. 연속적인 추정값은 예상 에너지 소비(Expected Energy Consumption), 슬립, 진동, 통과 시간(Traversal Time)을 설명한다. 이러한 표현을 분리하면 최적화 알고리즘(Optimization Algorithms)이 허용할 수 없는 안전 위험(Unacceptable Safety Hazards)을 일반적인 수치 비용(Numerical Penalties)으로 취급하는 것을 방지할 수 있다.

계획된 경로(Planned Path)가 물리적으로 실현 가능한지 평가하려면 차량 기하학(Vehicle Geometry)을 포함해야 한다. 바퀴 직경(Wheel Diameter), 윤거(Track Width), 축간거리(Wheelbase), 최저지상고(Ground Clearance), 차체 돌출부(Chassis Overhang)는 장애물 극복(Obstacle Negotiation)과 지형 접촉(Terrain Contact)에 영향을 미친다. 차량 중심(Vehicle Center)을 기준으로 장애물이 없는 것처럼 보이는 경로라도 바퀴 낙하(Wheel Drop), 차체 하부 충돌(Underbody Collision), 서스펜션 과신장(Suspension Overextension)을 발생시킬 수 있다. 따라서 차량 점유 영역을 고려한 경로 계획(Footprint-Aware Planning)은 기준점(Reference Point)만이 아니라 차량 전체 아래의 지형을 평가해야 한다.

차량 동역학(Vehicle Dynamics)은 정적인 기하학(Static Geometry)을 넘어서는 추가적인 제약조건을 발생시킨다. 속도, 가속도(Acceleration), 제동 능력(Braking Capability), 조향 곡률(Steering Curvature), 무게중심 위치(Center-of-Gravity Position)는 안전한 지형 통과(Safe Traversal)에 영향을 미친다. 경사면은 저속 직진 운동(Slow Straight-Line Motion) 중에는 허용 가능하지만 회전(Turning)이나 급격한 감속(Abrupt Deceleration) 중에는 위험할 수 있다. 경로 계획 인터페이스는 궤적 생성(Trajectory Generation) 과정에서 전복 안정성 여유도(Rollover Margins), 사용 가능한 접지력(Traction Availability), 예상 서스펜션 반응(Expected Suspension Response)을 고려할 수 있도록 관련 동적 한계(Dynamic Limits)를 제공해야 한다.

이동 비용 함수(Mobility Cost Functions)는 지형 특성(Terrain Characteristics)을 최적화 기준(Optimization Criteria)으로 변환한다. 이러한 함수는 이동 거리(Travel Distance), 예상 시간(Expected Time), 에너지 소비(Energy Consumption), 진동 노출(Vibration Exposure), 예측된 바퀴 슬립(Predicted Wheel Slip)을 결합할 수 있다. 가중치 선택(Weight Selection)은 임무 목표(Mission Objectives)를 반영해야 하지만 안전 필수 한계(Safety-Critical Limits)는 가중 최적화(Weighted Optimization)와 독립적으로 유지되어야 한다. 이러한 분리는 이동 시간이나 에너지 요구량 감소가 안정성(Stability), 통과 여유 공간(Clearance), 접지력 제약조건(Traction Constraints)을 위반하는 경로를 정당화하지 못하도록 보장한다.

불확실성 인지형 경로 계획(Uncertainty-Aware Planning)은 지형 측정값(Terrain Measurements)이 희박하거나 예측의 신뢰성이 낮을 때 필요하다. 알려지지 않은 표면(Unknown Surfaces), 센서 가림(Sensor Occlusion), 위치 추정 오류(Localization Errors), 익숙하지 않은 재질 조건(Unfamiliar Material Conditions)은 주행 가능성 추정값(Traversability Estimates)에 영향을 미칠 수 있다. 인터페이스는 예측 비용(Predicted Costs)과 함께 신뢰도 정보(Confidence Information)를 제공해야 한다. 경로 계획기는 정보 부족을 안전한 지형의 근거로 가정하기보다 속도를 줄이거나 관측이 더 충분한 경로(Better-Observed Route)를 선택하거나 추가 센싱(Additional Sensing)을 요청할 수 있다.

시간적 일관성(Temporal Consistency)은 주행 중 지형 지도(Terrain Maps)와 차량 운용 조건(Vehicle Operating Conditions)이 변화하기 때문에 중요하다. 새로운 장애물(New Obstacles), 표면 변형(Surface Deformation), 강우(Rainfall), 적재하중 조건 변화(Changing Payload Conditions)는 이전의 경로 평가 결과(Route Evaluations)를 무효화할 수 있다. 경로 계획 인터페이스는 데이터 최신성(Data Freshness)을 식별하고 점진적 갱신(Incremental Updates)을 지원해야 한다. 재계획 메커니즘(Replanning Mechanisms)은 불필요한 경로 진동(Route Oscillation)이나 불안정한 주행 동작(Unstable Navigation Behavior)을 방지하기 위해 의미 있는 환경 변화(Meaningful Environmental Changes)와 측정 잡음(Measurement Noise)을 구분해야 한다.

공유 지형 메모리(Shared Terrain Memory)는 단일 로봇이 수집한 정보의 범위를 넘어 경로 계획을 확장할 수 있다. 함대 관측값(Fleet Observations)은 반복적인 바퀴 슬립(Wheel Slip), 이동 불능(Immobilization), 과도한 진동, 높은 에너지 소비와 관련된 위치를 식별할 수 있다. 경로 계획 인터페이스는 차량별 적용 가능성(Vehicle-Specific Applicability)과 신뢰도(Confidence)를 보존하면서 이러한 관측값을 통합할 수 있다. 대형 로봇(Larger Robot)이 수집한 정보가 이동 성능 한계(Mobility Limitations)가 서로 다른 소형 플랫폼(Smaller Platform)의 안전한 주행 가능성(Safe Traversability)을 자동으로 보장하는 것은 아니다.

실시간 구현(Real-Time Implementation)에는 계산(Computation), 통신(Communication), 갱신 주기(Update Frequency)에 대한 신중한 관리가 필요하다. 고해상도 지형 인식(High-Resolution Terrain Perception)은 전역 경로 계획(Global Planning), 국부 궤적 생성(Local Trajectory Generation), 저수준 운동 제어(Low-Level Motion Control)와 서로 다른 주기로 작동할 수 있다. 인터페이스는 데이터 교환 시점(Data Exchange Timing), 허용 가능한 지연시간(Acceptable Latency), 갱신 지연 시 대체 동작(Fallback Behavior)을 정의해야 한다. 계산 비용이 높은 지형 분석(Computationally Expensive Terrain Analysis)이 필수적인 충돌 회피 및 안정성 기능의 적시 실행(Timely Execution)을 방해해서는 안 된다.

모듈형 소프트웨어 아키텍처(Modular Software Architecture)는 지형 추정(Terrain Estimation), 비용 지도 생성(Cost-Map Generation), 경로 계획(Route Planning), 궤적 최적화(Trajectory Optimization), 운동 제어(Motion Control)를 분리한다. 표준화된 메시지 구조(Standardized Message Structures)는 모듈 사이에서 지형 속성(Terrain Attributes), 불확실성(Uncertainty), 차량 매개변수(Vehicle Parameters), 경로 계획 제약조건(Planning Constraints)을 전달할 수 있다. 명확한 인터페이스 계약(Interface Contracts)은 개별 구성요소(Components)가 독립적으로 발전할 수 있도록 하면서 통합(Integration)과 시험(Testing)을 단순화한다. 각 모듈은 자체 가정(Assumptions), 유효 조건(Validity Conditions), 실패 대응(Failure Responses)을 정의해야 한다.

검증(Validation)은 개별 알고리즘 정확도(Isolated Algorithm Accuracy)만이 아니라 인식부터 경로 계획까지의 전체 처리 체계(Complete Perception-to-Planning Chain)를 평가해야 한다. 현장 실험(Field Experiments)에서는 예측된 지형 비용(Predicted Terrain Costs)을 측정된 이동 시간(Measured Travel Time), 바퀴 슬립, 에너지 소비, 진동, 경로 완료 여부(Route Completion)와 비교할 수 있다. 시험에는 변화하는 지형(Changing Terrain), 불확실한 관측값(Uncertain Observations), 서로 다른 적재하중(Different Payloads), 예상하지 못한 장애물(Unexpected Obstacles)을 포함해야 한다. 특히 안전하다고 잘못 예측하는 오류(False-Safe Predictions), 지도 갱신 지연(Delayed Map Updates), 모듈 경계(Module Boundaries)에서 발생하는 실패에 주의를 기울여야 한다.

지형 인지형 경로 계획 인터페이스의 공학적 목표(Engineering Objective)는 지형에 대한 이해(Terrain Understanding)를 안전하고 물리적으로 실현 가능하며 임무 효율성이 높은 차량 운동(Vehicle Motion)으로 변환하는 것이다. 효과적인 인터페이스(Effective Interfaces)는 환경 조건(Environmental Conditions), 차량 성능(Vehicle Capabilities), 불확실성, 운용 제약조건(Operational Constraints) 사이의 관계를 보존한다. 환경 인식, 이동 성능 예측(Mobility Prediction), 경로 선택(Route Selection), 운동 제어를 연결함으로써 자율로봇(Autonomous Robots)은 실제 지형의 한계(Real Terrain Limitations)에 맞추어 주행 의사결정(Navigation Decisions)을 적응시킬 수 있다.
