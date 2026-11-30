**Volume 13. Mobility Dynamics Durability and Validation**

# 04. Terrain Driven Motor and Drivetrain Engineering

## 04.01 Wheel Radius and Required Drive Torque [w/Code]

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

휠 반경(Wheel Radius)은 다양한 지형 조건(Terrain Conditions)에서 작동하는 자율이동로봇(Autonomous Mobile Robot, AMR)의 요구 구동 토크(Required Drive Torque)에 직접적인 영향을 미치는 핵심 설계 변수이다. 휠 반경이 증가하면 일반적으로 기하학적 장애물 극복 능력(Geometric Obstacle Negotiation)이 향상되고 일부 접촉 관련 제약이 감소하지만, 동일한 종방향 구동력(Longitudinal Driving Force)을 발생시키는 데 필요한 토크는 증가한다. 따라서 모터 선정(Motor Selection)에서는 휠 형상, 차량 질량, 지형 저항, 가속 요구조건 및 동력전달계(Drivetrain)의 특성을 통합적으로 고려해야 한다.

휠 토크(Wheel Torque)와 종방향 구동력(Longitudinal Driving Force)의 기본 관계는 T = F × r로 표현된다. 여기서 T는 휠 차축(Wheel Axle)에 작용하는 토크, F는 접선 방향 구동력(Tangential Driving Force), r은 유효 구름 반경(Effective Rolling Radius)을 의미한다. 이상적인 구름 조건(Ideal Rolling Conditions)에서는 휠 반경이 두 배로 증가하면 동일한 구동력을 발생시키는 데 필요한 토크도 두 배로 증가한다. 그러나 실제 휠-지면 상호작용(Wheel-Ground Interaction)에서는 변형, 슬립(Slip), 침하(Sinkage), 접촉 손실(Contact Losses)이 발생하므로 유효 반경이 공칭 기하학적 반경(Nominal Geometric Radius)과 달라질 수 있다.

요구 구동력(Required Driving Force)은 차량의 움직임에 저항하는 여러 힘의 합으로 결정된다. 단순화된 종방향 모델(Longitudinal Model)에서 전체 요구 힘은 F_required = F_rolling + F_grade + F_acceleration + F_additional로 표현할 수 있다. 각 항은 구름 저항(Rolling Resistance), 경사면에서의 중력 저항(Gravitational Resistance), 가속 과정에서 발생하는 관성력(Inertial Force), 추가적인 지형 의존 저항(Terrain-Dependent Resistance)을 의미한다. 이에 대응하는 휠 토크는 충분한 접지력(Traction)을 유지하면서 이러한 부하를 극복해야 하며, 동력전달 효율(Drivetrain Efficiency)도 고려해야 한다.

구름 저항(Rolling Resistance)은 차량 중량, 타이어 특성 및 지면 조건에 따라 달라진다. 거의 평탄하고 단단한 지형에서는 F_rolling = Crr × m × g라는 단순화된 식을 사용할 수 있다. 여기서 Crr은 구름 저항 계수(Rolling Resistance Coefficient), m은 차량 질량(Vehicle Mass), g는 중력가속도(Gravitational Acceleration)를 의미한다. 경사면에서는 수직하중(Normal Load)에 해당하는 성분이 대략 m × g × cos(θ)로 변화한다. 연약지반(Soft Soil), 자갈, 잔디 및 변형 가능한 표면에서는 타이어 변형과 지반 변위로 인해 훨씬 큰 저항이 발생할 수 있다.

경사면 등판(Slope Climbing)에서는 지형 경사각이 증가함에 따라 추가적인 중력 저항이 발생한다. 종방향 경사 저항(Longitudinal Grade Resistance)은 F_grade = m × g × sin(θ)로 표현되며, θ는 경사각(Slope Angle)을 의미한다. 이러한 힘을 극복하려면 충분한 휠-지면 접지력(Wheel-Ground Traction)과 동력전달계 토크 용량(Drivetrain Torque Capacity)이 확보되어야 한다. 큰 휠은 동일한 경사 저항에 대해 더 높은 차축 토크를 요구하지만, 기하학적 장점으로 장애물 극복 능력을 향상시키고 일부 지형 간섭을 줄일 수 있다.

가속 요구조건(Acceleration Requirements)은 모터 용량 산정(Motor Sizing)에 중요한 영향을 미친다. 기본적인 관성력은 F_acceleration = m × a로 표현되며, a는 종방향 가속도(Longitudinal Acceleration)를 의미한다. 보다 정밀한 모델에서는 휠, 기어 및 모터 구성요소의 회전 관성(Rotational Inertia)을 포함해야 하며, 이는 실질적인 가속 부하를 증가시킨다. 급출발, 빈번한 속도 변화 및 반복적인 정지와 출발(Stop-and-Go Operation)은 일정 속도 주행보다 훨씬 높은 최대 토크(Peak Torque)를 요구할 수 있다.

다수의 구동 휠(Driven Wheels)을 사용하는 차량에서는 전체 종방향 구동력을 각 접촉 지점(Contact Points)에 분배해야 한다. 이상적인 균등 하중 조건(Equal-Load Conditions)에서는 4륜구동 로봇(Four-Wheel-Drive Robot)이 전체 구동력을 네 개의 휠에 거의 균등하게 분배할 수 있다. 그러나 서스펜션 관절 운동(Suspension Articulation), 불균일한 지형, 무게중심 이동(Center-of-Gravity Displacement), 휠 하중 감소(Wheel Unloading)로 인해 수직하중은 불균등해진다. 따라서 개별 모터의 요구 토크는 항상 균등한 힘 분배를 가정하기보다 실제 휠 하중 조건을 반영해야 한다.

6륜구동 로봇(Six-Wheel-Drive Robot)은 하중 분산(Load Sharing)과 접지력 관리(Traction Management)에 더 많은 가능성을 제공하지만, 휠 수가 증가한다고 해서 모든 모터의 요구 토크가 항상 감소하는 것은 아니다. 불균일한 지형을 통과할 때 일부 휠은 일시적으로 지면 접촉을 잃거나 유효 구동력을 전달하기에 충분한 수직하중을 확보하지 못할 수 있다. 이 경우 나머지 휠이 감소한 접지력 기여분을 보상해야 한다. 따라서 모터 용량 산정에서는 접촉 휠 수가 감소하는 상황과 개별 구동 장치에 발생할 수 있는 최대 하중을 고려해야 한다.

휠 반경은 차량 속도(Vehicle Speed)와 회전속도(Rotational Speed)의 관계에도 영향을 미친다. 이상적인 구름 조건에서 각속도(Angular Velocity)는 ω = v/r로 표현되며, v는 차량의 종방향 속도를 의미한다. 휠 반경이 증가하면 동일한 차량 속도를 유지하는 데 필요한 회전속도는 감소한다. 이는 기본적인 토크-속도 절충관계(Torque-Speed Tradeoff)를 형성한다. 큰 휠은 더 높은 차축 토크와 낮은 회전속도를 요구하는 반면, 작은 휠은 동일한 차량 운동에 대해 더 낮은 차축 토크와 높은 회전속도를 요구한다.

이상적인 휠을 통해 전달되는 기계적 동력(Mechanical Power)은 P = T × ω로 표현되며, 정상 구름 조건(Steady Rolling Conditions)에서는 P = F × v와 동일하다. 따라서 휠 반경만 변경한다고 해서 특정 종방향 힘과 차량 속도를 유지하는 데 필요한 이상적인 기계적 동력이 반드시 변화하는 것은 아니다. 그러나 실제 에너지 소비(Energy Consumption)는 휠 크기가 타이어 변형, 지형 상호작용, 회전 관성, 변속기 작동점(Transmission Operating Points), 기계적 손실(Mechanical Losses)에 영향을 미치므로 달라질 수 있다.

모터 토크(Motor Torque)는 휠 차축에 전달되는 토크와 구분해야 한다. 감속기(Gearbox)는 출력 회전속도를 감소시키는 대신 감속비(Gear Reduction Ratio)에 따라 출력 토크를 증가시킨다. 일반적인 감속 동력전달계에서 휠 토크는 T_wheel = T_motor × G × η로 근사할 수 있으며, G는 감속비, η는 동력전달 효율(Transmission Efficiency)을 의미한다. 따라서 요구 모터 토크는 요구 휠 토크를 유효 감속비와 효율의 곱으로 나누어 결정할 수 있다.

감속비 선정(Gear Ratio Selection)에서는 휠 토크 요구조건과 최대 차량 속도 및 모터 작동 한계(Motor Operating Limits) 사이의 균형이 필요하다. 높은 감속비는 저속 구동력(Low-Speed Tractive Capability)을 향상시킬 수 있지만, 최대 휠 회전속도를 제한하고 반사 관성(Reflected Inertia)이나 동력전달 손실을 증가시킬 수 있다. 반대로 낮은 감속비는 높은 출력 회전속도를 지원하지만 동일한 휠 구동력을 발생시키기 위해 더 큰 모터 토크를 요구한다. 적절한 감속비는 단일 운전 조건이 아니라 전체 모터 토크-속도 작동 영역(Motor Torque-Speed Envelope)을 평가하여 선정해야 한다.

지형 의존 저항(Terrain-Dependent Resistance)은 단순한 토크 계산만으로는 실외 로봇 플랫폼(Outdoor Robotic Platform)의 요구조건을 충분히 설명하기 어렵게 만든다. 연약지반에서는 다짐 저항(Compaction Resistance), 토사 밀어내기 저항(Bulldozing Resistance), 침하 관련 손실(Sinkage-Related Losses)이 발생하며, 암석 지형에서는 간헐적인 접촉력과 충격 하중(Impact Loading)이 발생한다. 휠 반경은 접촉 형상(Contact Geometry)과 장애물 맞물림(Obstacle Engagement)을 통해 이러한 현상에 영향을 미친다. 따라서 공학적 계산에서는 단순화된 종방향 모델과 지형별 측정값 또는 검증된 휠-지면 상호작용 모델을 결합해야 한다.

가용 접지력(Available Traction)은 추가적인 구동 토크가 실제로 얼마나 유용한지를 결정하는 독립적인 제한조건이다. 단순화된 마찰 표면(Frictional Surface)에서 최대 종방향 접지력은 F_traction,max = μ × N으로 근사할 수 있다. 여기서 μ는 유효 마찰계수(Effective Friction Coefficient), N은 구동 휠에 작용하는 수직하중을 의미한다. 명령된 휠 토크가 가용 접지력을 초과하는 접선 방향 힘을 발생시키면 추가적인 추진력이 생성되는 대신 휠 슬립(Wheel Slip)이 발생할 수 있다. 따라서 모터 토크를 증가시키는 것만으로는 부족한 지면 접착력(Ground Adhesion)을 보상할 수 없다.

유효 구름 반경(Effective Rolling Radius)은 공기압 타이어(Pneumatic Tires) 또는 유연한 타이어(Compliant Tires)를 사용할 때 특히 중요하다. 타이어 처짐(Tire Deflection)은 차축 회전과 실제 차량 이동거리 사이의 관계를 변화시키며, 무거운 적재하중이나 낮은 공기압 조건에서 이러한 영향이 커진다. 하중 상태 반경(Loaded Radius), 기하학적 반경(Geometric Radius), 운동학적 구름 반경(Kinematic Rolling Radius)은 서로 다를 수 있다. 정확한 토크 및 속도 계산에서는 모든 휠 치수를 동일하게 취급하지 않고 적절하게 정의된 반경과 측정된 운전 조건을 사용해야 한다.

총질량 600 kg, 유효 휠 반경 0.25 m, 독립 구동 휠 네 개를 갖춘 실외 로봇(Outdoor Robot)을 예로 들 수 있다. 평탄한 지형에서 구름 저항 계수(Rolling Resistance Coefficient)가 0.05라면 전체 구름 저항은 약 294 N으로 계산된다. 이상적인 균등 구동력 분배(Equal Driving Force Distribution)를 가정하면 각 휠은 약 73.6 N의 구동력을 제공해야 하며, 이는 약 18.4 Nm의 차축 토크(Axle Torque)에 해당한다. 이 값에는 가속, 동력전달 손실 및 추가적인 지형 저항이 포함되지 않는다.

동일한 차량이 10도 경사면을 등판하면 중력 저항(Gravitational Resistance)은 약 1,022 N으로 증가하며, 동일한 단순화 계수를 적용한 구름 저항은 약 290 N이 된다. 가속을 고려하지 않은 전체 종방향 저항은 약 1,312 N이다. 네 개의 구동 휠에 힘이 균등하게 분배된다고 가정하면 각 휠의 요구 차축 토크는 약 82 Nm가 된다. 이 예시는 기본적인 평지 주행 토크 요구조건에 비해 지형 경사각이 얼마나 지배적인 영향을 미칠 수 있는지를 보여준다.

계산된 토크 값은 최종 모터 정격(Motor Ratings)이 아니라 이상화된 운전 요구조건(Idealized Operating Demands)을 나타낸다. 실제 공학적 선정에서는 일시적인 장애물 접촉(Transient Obstacle Engagement), 불균등한 휠 하중, 가속, 감속기 효율, 모터 열적 한계(Motor Thermal Limits), 지형 저항의 불확실성을 추가로 고려해야 한다. 최대 토크 성능(Peak Torque Capability)은 단시간의 과도 현상에서 특히 중요하며, 연속 토크 성능(Continuous Torque Capability)은 허용 온도 한계를 초과하지 않고 장시간 운전할 수 있는지를 결정한다.

실용적인 계산 절차(Computational Workflow)에서는 휠 반경, 차량 질량, 경사각, 구름 저항 및 가속도의 다양한 조합에 대해 토크 요구조건을 평가할 수 있다. 파이썬 기반 계산(Python-Based Calculations)을 활용하면 일관된 물리적 가정 아래 매개변수 변화 분석(Parameter Sweeps)을 수행하고 가장 높은 부하가 발생하는 운전 조건을 식별할 수 있다. 이러한 계산에서는 전체 차량 구동력, 개별 휠 구동력, 차축 토크, 모터축 토크, 회전속도 및 추정 동력을 별도로 제시하여 기계적 물리량 사이의 혼동을 방지해야 한다.

민감도 분석(Sensitivity Analysis)은 주요 설계 변수(Dominant Design Variables)를 식별하는 효과적인 방법이다. 요구 종방향 구동력이 일정할 때 휠 토크는 유효 반경에 선형적으로 비례하며, 차량 질량은 중력 저항과 관성 저항에 직접적인 영향을 미친다. 경사각은 삼각함수에 따른 비선형 효과(Nonlinear Trigonometric Effects)를 발생시키며, 지형 저항은 수분 함량, 다짐 상태 및 휠 하중에 따라 크게 달라질 수 있다. 이러한 관계를 분석하면 어떤 가정에 정밀한 측정이 필요한지, 어떤 변수에 보수적인 추정(Conservative Estimation)을 적용할 수 있는지 판단할 수 있다.

설계 여유도(Design Margins)는 모든 조건에 동일한 안전계수(Safety Factor)를 적용하기보다 실제 운용 환경을 반영해야 한다. 예측 가능한 바닥에서 작동하는 실내 로봇(Indoor Robots)은 비교적 안정적인 구름 저항을 경험하지만, 실외 로봇은 변화하는 접지력, 장애물 및 접촉 조건에 노출된다. 연속 운전, 가속, 장애물 극복 및 비정상 하중(Abnormal Loading)에 대해 각각 별도의 여유도를 설정하면 모든 토크 요구값에 단일 배율을 적용하는 방식보다 합리적이고 검증 가능한 동력전달계 선정 기준을 마련할 수 있다.

실험적 검증(Experimental Validation)에서는 예측된 토크 요구조건을 측정된 모터 전류(Motor Current), 추정 축 토크(Estimated Shaft Torque), 휠 회전속도, 차량 가속도 및 지형 경사각과 비교해야 한다. 가능하다면 직접 토크 측정(Direct Torque Measurement)을 수행하여 동력전달계 모델의 신뢰도를 높일 수 있다. 예측값과 관측값 사이의 차이는 잘못된 저항계수, 휠 슬립, 동력전달 손실, 타이어 변형 또는 불균등한 하중 분배를 나타낼 수 있다. 대표적인 지형 조건에서 반복 시험을 수행하면 모델 보정(Model Calibration)의 신뢰성을 향상시킬 수 있다.

궁극적으로 휠 반경과 요구 구동 토크는 접지력 성능(Traction Capability), 모터 속도 한계(Motor Speed Limits), 동력전달 효율(Transmission Efficiency), 운용 내구성(Operational Durability)과 함께 평가해야 한다. 설계 목표는 단순히 가용 토크를 최대화하는 것이 아니라 의도된 운용 영역(Operating Envelope) 전체에서 필요한 종방향 구동력을 안정적으로 제공할 수 있는 동력전달계를 구축하는 것이다. 검증된 토크 용량 산정 모델(Torque-Sizing Model)은 이후 장애물 등판, 경사면 주행 성능, 열 부하(Thermal Loading), 다륜 구동 토크 배분(Multiwheel Torque Allocation)을 분석하기 위한 기초가 된다.

## 04.02 Obstacle Climbing Torque Margins

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

장애물 등판(Obstacle Climbing)은 자율이동로봇(Autonomous Mobile Robot, AMR)의 동력전달계(Drivetrain)에 가장 높은 부하를 발생시키는 운전 조건 중 하나이다. 차량이 수직 단차, 연석, 암석 및 불규칙한 지형을 만날 때 휠-지면 접촉력(Wheel-Ground Contact Force)이 급격하게 변화하기 때문이다. 정상 구름 운동(Steady Rolling Motion)과 달리 장애물 극복에는 기하학적 저항(Geometric Resistance)을 극복하면서 차량 질량의 일부를 들어 올리기 위한 추가 토크가 필요하다. 적절한 토크 여유도(Torque Margin)는 장애물 높이, 휠 반경, 하중 분포, 가용 접지력 및 과도 동력전달 부하를 고려해야 한다.

기본적인 등판 메커니즘(Climbing Mechanism)은 구동 휠(Driven Wheel)이 장애물의 수직면에 접촉하면서 시작된다. 전진 운동이 계속되면 충분한 구동 토크와 접지력이 확보된 경우 휠은 장애물 모서리를 중심으로 회전할 수 있다. 이 과정에서 유효 회전 중심(Effective Pivot Point)은 지면 접촉 영역에서 장애물 모서리 방향으로 이동한다. 휠은 자신이 지지하는 하중을 들어 올리는 과정에서 발생하는 중력 모멘트(Gravitational Moment)를 극복할 만큼 충분한 모멘트를 생성해야 하며, 이는 일반적인 구름 저항과 상당히 다른 조건을 형성한다.

이상적인 강체 휠(Rigid Wheel)이 날카로운 수직 단차에 접근하는 경우, 휠 반경에 대한 장애물 높이의 비율은 요구 등판 토크(Required Climbing Torque)에 큰 영향을 미친다. 장애물 높이를 h, 휠 반경을 r이라고 하면 h가 r에 가까워질수록 기하학적 등판이 점점 어려워진다. 휠 중심이 장애물 모서리보다 높은 위치에 있는 단순화된 준정적 모델(Quasi-Static Model)에서 모서리와 휠 중심 사이의 수평거리는 x = sqrt(2rh − h²)로 표현된다. 이러한 기하학적 관계는 휠 회전 중 발생하는 중력 저항을 추정하는 기초가 된다.

단순화된 단일 휠 모델(Single-Wheel Model)에서 장애물 모서리를 중심으로 발생하는 중력 모멘트는 T_corner = W × sqrt(2rh − h²)로 근사할 수 있으며, W는 해당 휠이 지지하는 수직하중(Vertical Load)을 의미한다. 이 식은 이상화된 접촉 조건에서 휠을 들어 올리기 시작하는 데 필요한 모멘트를 설명하며, 모든 상황에 적용할 수 있는 보편적인 모터 토크 요구조건을 의미하지는 않는다. 실제 차축 토크(Axle Torque)는 접촉력의 기하학적 관계, 가용 마찰력, 타이어 변형, 다른 휠에서 발생하는 힘, 장애물 모서리가 안정적인 회전 중심을 제공하는지에 따라 달라진다.

장애물 높이와 휠 반경의 비율(Obstacle-to-Radius Ratio)은 서로 다른 이동성 구성(Mobility Configuration)을 비교하는 중요한 무차원 매개변수(Dimensionless Parameter)이다. 장애물 높이에 대한 반경의 상대적인 비율이 작을수록 일반적으로 유리한 등판 기하학적 조건이 형성되며, 비율이 커질수록 장애물 극복이 어려워진다. 따라서 휠 반경을 증가시키면 장애물 접근 및 극복 능력을 향상시킬 수 있지만, 동일한 접선 방향 구동력(Tangential Driving Force)을 생성하는 데 필요한 토크도 증가한다. 휠 크기 선정에서는 기하학적 등판 이점과 모터 및 동력전달계의 한계 사이에서 균형을 확보해야 한다.

실용적인 토크 용량 산정(Torque Sizing)은 전체 차량 중량을 휠 수로 균등하게 나누는 방식보다 각 구동 휠에 작용할 것으로 예상되는 수직하중에서 시작해야 한다. 장애물과 접촉하는 과정에서는 서스펜션 압축(Suspension Compression), 차체 피치(Chassis Pitch), 적재물 위치(Payload Position), 휠 하중 감소(Wheel Unloading)에 의해 수직하중이 크게 재분배될 수 있다. 장애물과 접촉하는 휠은 공칭 정적 하중(Nominal Static Load)과 상당히 다른 하중을 받을 수 있다. 따라서 신뢰성 있는 계산에서는 차량 전체에 걸쳐 대표적인 하중 분포와 불리한 하중 분포를 함께 검토해야 한다.

4륜구동 플랫폼(Four-Wheel-Drive Platform)은 후륜보다 전륜이 먼저 단차에 접촉할 때 특정 휠에 하중이 집중되는 현상을 경험할 수 있다. 차체가 위쪽으로 피치 운동을 시작하는 동안 전륜 서스펜션이 압축되면서 개별 휠의 수직하중과 가용 접지력이 변화할 수 있다. 후륜은 추가적인 추진력(Propulsion)을 제공하여 전륜이 장애물을 극복하도록 지원할 수 있다. 따라서 전륜 모터의 요구 토크는 장애물 형상뿐 아니라 동력전달계 전체에서 발생하는 구동력의 협조적 생성(Coordinated Force Generation)에 따라 결정된다.

6륜구동 플랫폼(Six-Wheel-Drive Platform)은 적절한 서스펜션 및 차체 구성을 갖춘 경우 장애물 극복 능력을 향상시킬 수 있는 추가적인 접촉 기회를 제공한다. 전륜이 장애물을 등판하는 동안 중륜과 후륜은 지속적으로 추진력을 공급하고 차량 중량을 지지할 수 있다. 그러나 불균등한 하중 분담(Uneven Load Sharing)으로 인해 일부 휠의 하중이 매우 작아지거나 일시적으로 지면 접촉을 잃을 수도 있다. 따라서 토크 배분(Torque Allocation)에서는 여섯 개의 구동 휠이 항상 동일하게 기여한다고 가정하지 않고 변화하는 접촉 상태(Contact States)를 고려해야 한다.

장애물 등판 토크 여유도(Obstacle Climbing Torque Margin)는 연속 운전 토크(Continuous Operating Torque)와 단시간 최대 토크(Short-Duration Peak Torque)를 구분해야 한다. 연속 토크는 과도한 발열 없이 반복적인 저속 운전을 지속할 수 있는지를 결정하며, 최대 토크는 높은 구동력이 필요한 짧은 등판 상황을 지원한다. 순간적으로 높은 토크를 발생시킬 수 있는 모터라도 장애물 극복이 반복되면서 열이 축적된다면 적합하지 않을 수 있다. 따라서 듀티 사이클(Duty Cycle), 냉각 조건(Cooling Conditions), 장애물 등판 빈도는 모터 선정에 반영되어야 한다.

요구 토크 여유도(Required Torque Margin)는 가용 휠 토크(Available Wheel Torque)와 예측된 등판 토크(Predicted Climbing Torque)의 차이로 개념적으로 표현할 수 있다. 정규화된 여유도(Normalized Margin)는 M_T = (T_available − T_required)/T_required로 정의할 수 있으며, 두 토크 값은 동일한 차축과 운전 조건을 기준으로 해야 한다. 양의 값은 모델에서 예측한 요구조건보다 공칭 토크 용량이 크다는 것을 의미하고, 음의 값은 용량이 부족함을 의미한다. 이러한 비교에서는 해당 회전속도와 허용 운전시간에서 실제로 사용할 수 있는 모터 토크를 적용해야 한다.

토크 여유도만으로는 장애물 등판 성공을 보장할 수 없는데, 접지력(Traction)이 제한 요인(Limiting Factor)이 될 수 있기 때문이다. 휠은 과도한 슬립이나 불안정한 접촉 거동 없이 필요한 접촉력을 전달해야 한다. 젖은 콘크리트, 느슨한 자갈, 진흙 또는 변형 가능한 토양에서는 모터 토크 용량이 충분하더라도 가용 접지력이 부족할 수 있다. 따라서 등판 가능성(Climbing Feasibility)을 판단하려면 기하학적 접근 가능성, 토크 가용성, 마찰 한계(Friction Limits), 차량 안정성(Vehicle Stability)을 동시에 평가해야 한다.

타이어 유연성(Tire Compliance)은 접촉 형상을 변화시키고 유한한 접촉 영역에 힘을 분산시킴으로써 이상적인 강체 휠 등판 메커니즘을 수정한다. 공기압 타이어(Pneumatic Tire) 또는 탄성중합체 타이어(Elastomeric Tire)는 장애물 모서리에 접촉하면서 변형되어 국부 접촉 응력(Local Contact Stress)을 감소시키고 유효 회전 중심의 기하학적 관계를 변화시킬 수 있다. 타이어 강성, 공기압, 장애물 형상 및 지지 하중에 따라 이러한 변형은 등판에 도움이 되거나 방해가 될 수 있다. 따라서 강체 휠 근사 모델이 충분하지 않은 경우에는 측정된 타이어 거동을 반영해야 한다.

장애물 모서리 형상(Obstacle Edge Geometry) 역시 토크 요구조건에 영향을 미친다. 날카로운 직사각형 단차는 둥근 연석, 경사진 암석 또는 불규칙한 콘크리트 파편과 서로 다른 접촉 조건을 형성한다. 둥근 모서리는 보다 점진적인 접촉 전환(Contact Transition)을 가능하게 하지만, 날카로운 모서리는 응력을 집중시키고 힘의 방향을 급격하게 변화시킬 수 있다. 불규칙한 장애물에서는 여러 접촉점이 동시에 형성될 수 있다. 따라서 공학적 평가에서는 이상적인 수직 단차 계산에만 의존하지 않고 실제 운용 환경에서 예상되는 장애물 형상을 반영해야 한다.

동적 장애물 접촉(Dynamic Obstacle Engagement)은 준정적 중력 저항(Quasi-Static Gravitational Resistance)을 초과하는 추가 하중을 발생시킨다. 움직이는 휠이 장애물과 충돌할 때 충격력(Impact Force)은 접근 속도, 타이어 강성, 서스펜션 유연성, 유효 질량(Effective Mass), 감쇠(Damping)에 따라 달라진다. 급격한 접촉 변화는 과도 토크 교란(Transient Torque Disturbance)과 높은 동력전달계 응력을 발생시킬 수 있다. 이러한 현상은 지속시간이 짧더라도 정상 등판 하중을 초과할 수 있다. 따라서 접근 속도 관리(Approach-Speed Management)와 기계적 유연성(Mechanical Compliance)은 동력전달계 보호의 중요한 요소이다.

보수적인 설계 과정(Conservative Design Process)에서는 여러 차량 속도와 적재하중 조건에서 장애물 등판을 평가해야 한다. 저속 등판은 중력 저항과 지속적인 모터 토크의 영향을 크게 받는 반면, 고속 접촉에서는 충격 하중과 동적 에너지 전달(Dynamic Energy Transfer)이 중요해진다. 최대 적재하중(Maximum Payload) 조건에서는 무게중심이 이동하고 특정 휠이 지지하는 하중이 증가할 수 있다. 무거운 적재하중, 불리한 서스펜션 위치 및 제한된 접지력이 결합된 조건은 공칭 차량 운전보다 더 높은 부하를 발생시키는 경우가 많다.

감속기(Gear Reduction)는 장애물 극복 과정에서 사용할 수 있는 토크에 큰 영향을 미친다. 높은 감속비(Higher Reduction Ratio)는 동일한 모터 토크에서 휠 차축 토크를 증가시킬 수 있지만, 도달 가능한 휠 회전속도를 낮추고 추가적인 기계적 손실을 발생시킬 수 있다. 감속기 효율(Gearbox Efficiency), 백래시(Backlash), 구조 강도(Structural Strength), 허용 최대 하중(Permissible Peak Loading)을 모터 정격과 함께 고려해야 한다. 감속기, 커플링, 차축 또는 휠 체결부가 해당 하중을 안전하게 전달할 수 없다면 모터의 최대 토크에 의존하는 동력전달계 설계는 적절하지 않다.

모터 제어 거동(Motor Control Behavior)은 등판 성능에 상당한 영향을 미칠 수 있다. 과도한 토크 명령은 휠 공회전(Wheel Spin), 급격한 차체 운동 또는 불필요한 기계적 응력을 발생시킬 수 있으며, 지나치게 제한적인 전류 한계(Current Limits)는 극복 가능한 장애물조차 통과하지 못하게 만들 수 있다. 제어된 토크 증가(Controlled Torque Ramping), 휠 속도 피드백(Wheel-Speed Feedback), 접지력 인식 제한(Traction-Aware Limiting)은 구동력 전달을 개선할 수 있다. 독립 구동 다륜 플랫폼에서는 협조 제어(Coordinated Control)를 통해 가용 접지력과 변화하는 휠 접촉 조건에 따라 추진력을 분배할 수 있다.

시뮬레이션(Simulation)은 실제 시험 전에 등판 토크 여유도를 평가할 수 있는 효과적인 환경을 제공한다. 다물체 차량 모델(Multibody Vehicle Model)은 차체 피치, 서스펜션 스트로크(Suspension Travel), 휠 접촉 전환 및 동력전달계 토크 분배를 표현할 수 있다. 접촉 모델(Contact Model)에는 가능한 범위에서 현실적인 마찰, 타이어 강성 및 장애물 형상을 포함해야 한다. 장애물 높이, 휠 반경, 적재하중 및 접근 속도에 대한 매개변수 변화 분석(Parameter Sweep)을 수행하면 주요 한계 조건을 식별하고 초기 모터 및 감속기 선정에 활용할 수 있다.

실험적 검증(Experimental Validation)은 필수적이다. 장애물 접촉 역학(Obstacle Contact Mechanics)은 단순화된 모델에서 정확하게 표현하기 어려운 가정에 민감하기 때문이다. 계측 장비를 적용한 등판 시험(Instrumented Climbing Test)에서는 모터 전류, 추정 또는 측정 토크, 휠 속도, 차체 피치, 서스펜션 변위 및 장애물 치수를 기록해야 한다. 예측 토크 피크(Predicted Torque Peak)와 실제 관측값을 비교하면 모델링 오류와 예상하지 못한 하중 집중을 식별할 수 있다. 통제된 조건에서 반복 시험을 수행하면 접근 정렬 상태와 표면 마찰에 따른 변동도 확인할 수 있다.

대표적인 검증 프로그램(Validation Program)에서는 설정된 안전 한계(Safety Limits) 내에서 장애물 높이를 점진적으로 증가시키고 여러 접근 조건을 적용해야 한다. 무부하(Unloaded) 및 최대 적재하중(Fully Loaded) 구성, 서로 다른 타이어 공기압, 대체 서스펜션 설정을 비교할 수 있다. 장애물 통과 성공 여부는 휠 슬립, 최대 토크, 모터 온도, 충격 강도(Impact Severity), 구조적 응답(Structural Response)과 함께 평가해야 한다. 과도한 기계적 하중을 통해서만 성공한 장애물 통과를 자동으로 허용 가능한 설계 결과로 판단해서는 안 된다.

토크 여유도 선정(Torque Margin Selection)에서는 휠 하중, 지형 마찰, 접촉 형상, 동력전달 효율 및 측정 정확도의 불확실성을 반영해야 한다. 임의의 보편적 배율을 적용하기보다 정의된 운전 시나리오(Operating Scenarios), 검증된 모델(Validated Models), 구성요소 한계(Component Limitations)를 기반으로 여유도를 설정해야 한다. 정상 등판(Normal Climbing), 예외적인 장애물(Exceptional Obstacles), 복구 기동(Recovery Maneuvers)에 대해서는 별도의 평가가 적절할 수 있다. 이러한 구분은 불필요한 모터 과대 선정(Motor Oversizing)을 방지하면서 까다로운 현장 조건에 필요한 성능을 확보하는 데 도움이 된다.

궁극적으로 장애물 등판 토크 공학(Obstacle Climbing Torque Engineering)은 휠 형상, 중력 하중, 접지력, 서스펜션 거동, 동력전달계 용량 및 제어 응답에 대한 통합적인 이해를 요구한다. 설계 목표는 기계적 한계, 열적 한계(Thermal Limits), 안정성 한계(Stability Limits)를 초과하지 않으면서 장애물을 안정적으로 극복할 수 있는 운용 영역(Operating Envelope)을 확립하는 것이다. 시뮬레이션과 반복 가능한 현장 측정으로 뒷받침되는 명확한 토크 여유도는 지형 대응 자율이동로봇(Terrain-Capable Autonomous Mobile Robot)의 모터 및 동력전달 장치 선정을 위한 검증 가능한 공학적 기반을 제공한다.

## 04.03 Slope Climbing Descent and Holding Brake Margins

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

경사면 등판(Slope Climbing), 제어된 내리막 주행(Controlled Descent), 정지 상태 유지(Stationary Holding)는 경사진 지형에서 운용되는 자율이동로봇(Autonomous Mobile Robot, AMR)의 서로 구별되지만 밀접하게 연관된 세 가지 동력전달계(Drivetrain) 요구조건이다. 오르막 주행에서는 중력 저항(Gravitational Resistance)을 극복하기 위한 충분한 추진력이 필요하며, 내리막 주행에서는 의도하지 않은 가속을 방지하기 위한 제어된 제동(Controlled Braking)이 요구된다. 정지 상태 유지에는 추진 동력을 사용할 수 없거나 제어 시스템에 고장이 발생한 상황에서도 차량이 움직이지 않아야 한다는 추가적인 안전 요구조건(Safety Requirement)이 적용된다.

경사면에 위치한 차량에 작용하는 기본적인 종방향 중력(Longitudinal Gravitational Force)은 F_grade = m × g × sin(θ)로 표현된다. 여기서 m은 차량의 총질량(Total Vehicle Mass), g는 중력가속도(Gravitational Acceleration), θ는 경사각(Slope Angle)을 의미한다. 이 힘은 차량이 이동하려는 방향과 관계없이 항상 경사면 아래쪽으로 작용한다. 오르막 주행에서는 동력전달계가 이러한 저항을 극복해야 하며, 내리막 주행에서는 중력에 의한 움직임을 조절하기 위해 추진력 또는 제동력을 발생시켜야 한다.

경사면에 수직으로 작용하는 수직하중(Normal Force)은 단순화된 강체 차량 모델(Rigid Vehicle Model)에서 N = m × g × cos(θ)로 근사할 수 있다. 이 관계는 가용 휠-지면 접지력(Available Wheel-Ground Traction)이 구동 휠에 작용하는 수직하중에 의존하기 때문에 중요하다. 경사각이 증가하면 차량을 아래쪽으로 끌어당기는 중력 성분은 증가하지만 전체 수직하중은 감소한다. 따라서 급경사 지형에서는 추진력 요구조건이 증가하는 동시에 가용 마찰력(Available Frictional Force)이 감소할 수 있다.

오르막 주행 토크 요구조건(Uphill Torque Requirements)에는 중력 저항, 구름 저항(Rolling Resistance), 가속 요구조건(Acceleration Demand), 추가적인 지형 의존 손실(Terrain-Dependent Losses)이 포함된다. 단순화된 종방향 관계식은 F_uphill = m × g × sin(θ) + Crr × m × g × cos(θ) + m × a + F_additional로 표현된다. 이에 대응하는 전체 휠 토크는 T_total = F_uphill × r로 근사할 수 있으며, r은 유효 휠 반경(Effective Wheel Radius)을 의미한다. 개별 모터의 요구 토크는 필요한 구동력이 각 구동 휠에 어떻게 분배되는지에 따라 달라진다.

휠 반경(Wheel Radius)은 경사면 주행 능력(Slope Capability)과 동력전달계 용량 산정(Drivetrain Sizing) 사이에서 중요한 절충관계(Tradeoff)를 형성한다. 큰 휠은 동일한 종방향 구동력을 발생시키기 위해 더 높은 차축 토크(Axle Torque)를 요구하지만, 장애물 극복 능력과 지형 접촉 형상(Terrain Contact Geometry)을 개선할 수 있다. 작은 휠은 동일한 구동력에 필요한 토크를 줄이는 대신 특정 차량 속도에서 회전속도를 증가시킨다. 따라서 모터와 감속기(Gearbox) 선정에서는 저속 등판 토크 요구조건과 정상 운전에 필요한 회전속도를 모두 충족해야 한다.

경사면 등판 성능은 공칭 토크(Nominal Torque)나 구속 토크(Stall Torque) 정격에만 의존하지 않고 실제 모터 토크-속도 작동 영역(Motor Torque-Speed Envelope)을 기준으로 평가해야 한다. 전기모터는 짧은 시간 동안 높은 최대 토크(Peak Torque)를 제공할 수 있지만, 장시간 등판에서는 연속 토크(Continuous Torque)가 상당히 낮아질 수 있다. 감속기 효율(Gearbox Efficiency), 모터 전류 제한(Motor Current Limits), 배터리 전압(Battery Voltage), 온도는 휠에서 사용할 수 있는 토크에 영향을 미친다. 지속적인 오르막 주행은 유지 가능한 전기적 및 열적 한계 내에서 이루어져야 한다.

접지력(Traction)은 달성 가능한 경사면 등판 성능에 별도의 제약조건을 형성한다. 단순화된 마찰 모델(Friction Model)에서 최대 종방향 접지력은 F_traction,max = μ × N_driven으로 표현된다. 여기서 μ는 유효 마찰계수(Effective Friction Coefficient), N_driven은 구동 휠이 지지하는 수직하중의 합을 의미한다. 요구 오르막 구동력이 이 한계를 초과하면 모터 토크가 충분하더라도 휠 슬립(Wheel Slip)이 발생할 수 있다. 표면 수분, 느슨한 지반 재료, 타이어 구조 및 휠 하중은 이러한 제한에 큰 영향을 미친다.

차량 안정성(Vehicle Stability)도 반드시 고려해야 한다. 경사면 주행 능력은 접지력과 토크만으로 결정되지 않기 때문이다. 휠 접촉 영역(Wheel Contact Region)에 대한 무게중심(Center of Gravity)의 위치는 종방향 하중 이동(Longitudinal Load Transfer)과 전복 위험(Overturning Risk)에 영향을 미친다. 높은 무게중심, 짧은 휠베이스(Wheelbase), 불리한 적재물 위치는 허용 등판각(Allowable Climbing Angle)을 감소시킬 수 있다. 서스펜션 관절 운동(Suspension Articulation)과 불균일한 지형은 휠 하중을 추가로 변화시키므로 안전한 운용 영역(Safe Operating Envelope)을 정의하기 위해 안정성 분석이 필수적이다.

내리막 주행(Downhill Travel)에서는 중력이 전진 운동에 대한 저항이 아니라 차량을 가속시키는 외란(Driving Disturbance)으로 작용한다. 동력전달계는 차량 속도를 조절하고 제어되지 않은 가속을 방지하기 위해 적절한 반대 방향의 힘을 발생시켜야 한다. 경사각에 따라 구름 저항이 내리막 운동을 부분적으로 억제할 수 있지만, 안전한 하강을 위해 구름 저항만으로 충분하다고 가정해서는 안 된다. 제동 시스템(Braking System)은 다양한 적재하중, 지형 및 접지력 조건에서 예측 가능한 감속 성능을 제공해야 한다.

회생 제동(Regenerative Braking)은 전기 구동계(Electric Drivetrain)가 내리막 주행 중 차량의 기계적 에너지 일부를 전기 에너지로 변환할 수 있도록 한다. 그러나 회생 제동 능력은 모터 회전속도, 인버터 특성(Inverter Characteristics), 배터리 충전 수용 능력(Battery Charge Acceptance), 배터리 관리 시스템(Battery Management System, BMS)의 제한에 따라 달라진다. 완전히 충전되었거나 온도가 낮은 배터리는 회생 전류(Regenerative Current)를 제한하여 가용 전기 제동 토크를 감소시킬 수 있다. 따라서 회생 제동을 내리막 운동을 제어하는 유일하게 보장된 수단으로 취급해서는 안 된다.

동적 제동(Dynamic Braking)과 마찰 제동(Friction Braking)은 내리막 주행 에너지를 관리하는 대체 방법을 제공한다. 동적 제동은 적절한 전기 회로를 통해 발생한 전기 에너지를 소산시킬 수 있으며, 기계식 마찰 브레이크(Mechanical Friction Brake)는 운동에너지와 위치에너지를 열로 변환한다. 각 방식에는 장시간 하강 중 고려해야 하는 열적 한계(Thermal Limits)와 용량 제한(Capacity Limitations)이 존재한다. 견고한 제동 구조(Robust Braking Architecture)는 가용 용량과 고장 조건에 따라 회생 제동, 동적 제동 및 기계식 제동을 협조적으로 제어할 수 있다.

제어된 내리막 주행에 필요한 제동 토크(Braking Torque)는 중력 하중, 구름 저항, 차량 가속도 및 휠 반경에 따라 결정된다. 일정한 속도로 내리막을 주행하는 경우 제동 시스템은 반대 방향 저항을 고려한 순수 내리막 힘(Net Downhill Force)과 균형을 이루어야 한다. 명령된 감속(Commanded Deceleration)을 수행할 때는 차량 속도를 줄이기 위한 추가 제동력이 필요하다. 토크 계산에서는 차량 전체의 제동 요구량(Total Vehicle Braking Demand)과 각 휠 또는 제동 액추에이터(Braking Actuator)에 할당되는 기여분을 구분해야 한다.

정지 유지 브레이크(Holding Brake)의 요구조건은 차량이 움직이지 않는 상태를 유지해야 한다는 점에서 동적 내리막 제동(Dynamic Descent Braking)과 다르다. 경사면에서는 차량을 아래쪽으로 이동시키려는 중력 성분을 휠-지면 접촉력과 체결된 제동 시스템이 저항해야 한다. 단순화된 전체 휠 정지 유지 토크(Total Wheel Holding Torque)는 T_hold = m × g × sin(θ) × r로 표현할 수 있으며, 구름 저항이 제공하는 유리한 효과는 고려하지 않는다. 이 값은 실제 제동 구성(Braking Configuration)에 따라 분배되어야 한다.

기계식 정지 유지 브레이크(Mechanical Holding Brake)는 전원 상실(Power Loss), 비상 정지(Emergency Stop), 통신 장애(Communication Failure) 상황에서도 정지 상태를 유지해야 하는 로봇에 특히 중요하다. 스프링 작동식 전기 해제 브레이크(Spring-Applied, Electrically Released Brake)는 전원이 제거되면 정상적으로 체결되는 정지 유지 기능을 제공할 수 있다. 그러나 브레이크 구조는 시스템 위험요소(System Hazards), 요구 정지 거동(Required Stopping Behavior), 적용 가능한 안전 요구조건에 따라 선정해야 한다. 정지 유지 브레이크가 해당 용도로 별도 정격을 갖추지 않았다면 반복적인 동적 정지에 적합하다고 자동으로 가정해서는 안 된다.

정지 유지 브레이크 여유도(Holding Brake Margin)는 최대 차량 질량, 경사각, 휠 반경, 브레이크 토크 허용오차(Brake Torque Tolerance), 마모(Wear), 온도 및 동력전달계 특성을 고려해야 한다. 제동 토크가 휠에 직접 작용하지 않고 모터축(Motor Shaft)에 적용되는 경우, 휠에서의 유효 정지 유지 능력(Effective Wheel Holding Capacity)은 감속비와 기계적 동력전달 특성에 따라 달라진다. 역구동 효율(Reverse-Drive Efficiency), 백래시(Backlash), 잠재적인 동력전달계 고장 형태(Failure Modes)를 평가해야 한다. 공칭 정방향 구동 효율(Nominal Forward-Drive Efficiency)이 정적 유지 조건을 정확하게 나타내지 못할 수 있기 때문이다.

정규화된 정지 유지 토크 여유도(Normalized Holding Torque Margin)는 M_hold = (T_brake_available − T_hold_required)/T_hold_required로 표현할 수 있으며, 두 값은 동일한 기계적 위치를 기준으로 환산되어야 한다. 양의 여유도는 가정된 조건에서 정격 브레이크 용량(Rated Brake Capacity)이 계산된 요구조건을 초과한다는 의미이다. 그러나 이러한 비교만으로 완전한 정지 유지 안전성(Holding Safety)이 입증되는 것은 아니다. 휠-지면 슬립, 브레이크 체결 신뢰성(Brake Engagement Reliability), 구조적 건전성(Structural Integrity), 제어 시스템 거동은 별도로 고려해야 할 요소이다.

총질량 600 kg, 휠 반경 0.25 m인 차량이 15도 경사면에 위치한 예를 고려할 수 있다. 경사면 아래쪽으로 작용하는 중력은 약 1,524 N이며, 이에 대응하는 전체 이상적 휠 정지 유지 토크(Ideal Wheel Holding Torque)는 약 381 Nm이다. 네 개의 휠 브레이크가 하중을 균등하게 분담한다면 각 브레이크는 설계 여유도를 적용하기 전에 휠 기준 약 95 Nm의 토크를 제공해야 한다. 실제 요구조건은 하중 분담이 불균등하거나 일부 휠만 유효한 제동 접촉을 유지하는 경우 더 높아질 수 있다.

다륜 차량(Multiwheel Vehicle)에서는 모든 휠이 경사 지형과 동일한 접촉 상태를 유지하지 않을 수 있으므로 제동력 분배(Brake Force Distribution)에 특별한 주의가 필요하다. 서스펜션 형상(Suspension Geometry), 적재물 이동(Payload Displacement), 표면 불규칙성(Surface Irregularities)은 개별 휠에 작용하는 수직하중을 감소시킬 수 있다. 브레이크가 충분한 기계적 토크를 제공하더라도 해당 타이어의 접지력이 정지 유지력을 전달하기에 부족할 수 있다. 따라서 정지 유지 능력은 브레이크, 타이어, 지형 및 차량 안정성을 결합한 문제로 평가해야 한다.

장시간 등판 및 하강 임무에서는 열적 성능(Thermal Performance)이 매우 중요하다. 오르막 주행에서는 모터와 동력전달계에서 지속적인 손실이 발생하며, 내리막 제동에서는 모터, 저항기 또는 마찰 부품에서 상당한 열이 발생할 수 있다. 등판, 정지, 하강이 반복되면 열적 응력(Thermal Stress)이 축적될 수 있다. 따라서 공학적 평가에는 개별 최대 정격(Peak Ratings)에만 의존하지 않고 대표적인 듀티 사이클(Duty Cycle), 주변 온도(Ambient Temperature), 냉각 성능(Cooling Performance), 구성요소 정격 저감(Component Derating)을 포함해야 한다.

시뮬레이션(Simulation)은 다양한 적재하중과 지형 조건에서 경사각에 따른 추진, 제동 및 정지 유지 요구조건을 평가할 수 있다. 종방향 차량 모델(Longitudinal Vehicle Model)은 초기 토크 추정값을 제공하며, 다물체 시뮬레이션(Multibody Simulation)은 하중 이동, 서스펜션 거동 및 휠 접촉 변화를 표현할 수 있다. 경사각, 휠 반경, 마찰계수(Friction Coefficient), 제동 구성에 대한 매개변수 변화 분석(Parameter Sweep)은 주요 운전 조건을 식별하는 데 도움이 된다. 모델의 가정은 측정된 차량 거동을 기반으로 보정해야 한다.

실험적 검증(Experimental Validation)에는 대표적인 경사면에서의 오르막 출발(Uphill Start), 지속 등판(Sustained Climbing), 제어된 내리막 주행, 비상 정지(Emergency Stopping), 정지 상태 유지(Stationary Holding)가 포함되어야 한다. 측정 항목에는 모터 전류, 휠 속도, 차량 가속도, 브레이크 체결 상태, 온도 및 휠 슬립 증거가 포함되어야 한다. 정지 유지 시험(Holding Test)에서는 정의된 하중 및 전원 상실 조건에서 차량이 움직이지 않는지 검증해야 한다. 모든 시험은 적절한 구속 장치(Restraints), 통제된 환경 및 안전 절차를 적용하여 수행해야 한다.

안전 여유도(Safety Margins)는 등판 추진력(Climbing Propulsion), 상용 제동(Service Braking), 비상 정지(Emergency Stopping), 정지 상태 유지에 대해 각각 별도로 설정해야 한다. 이러한 기능은 서로 다른 하중과 고장 메커니즘(Failure Mechanisms)을 경험하기 때문이다. 특정 경사면을 등판할 수 있는 동력전달계라도 안전한 내리막 주행이나 신뢰성 있는 정지 유지에 충분한 제동 용량을 갖추지 못할 수 있다. 따라서 공학적 합격 기준(Engineering Acceptance Criteria)에서는 허용 경사각, 적재하중, 속도, 정지 거동 및 정지 유지 시간을 독립적으로 명시해야 한다.

궁극적으로 경사면 이동성 공학(Slope Mobility Engineering)은 중력 하중, 모터 토크, 접지력, 차량 안정성, 제동 용량 및 열적 내구성(Thermal Endurance)에 대한 통합적인 평가를 요구한다. 최대 사용 가능 경사각(Maximum Usable Slope)은 동력전달계의 최대 토크만으로 결정되는 것이 아니라 관련 하위 시스템(SubSystem) 중 가장 취약한 요소에 의해 제한된다. 등판, 하강 및 정지 상태 유지를 구분하는 검증된 운용 영역(Validated Operating Envelope)은 신뢰성 있는 모터 선정, 브레이크 용량 산정(Brake Sizing), 지형 인식 제어(Terrain-Aware Control), 안전한 자율 운용(Safe Autonomous Operation)을 위한 기초를 제공한다.

## 04.04 Traction Power and Slip Losses

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

접지 동력(Traction Power)과 슬립 손실(Slip Losses)은 다양한 지형 조건에서 운용되는 자율이동로봇(Autonomous Mobile Robot)의 동력전달계 공학(Drivetrain Engineering)에서 기본적으로 고려해야 하는 요소이다. 구동 모터(Drive Motor)에서 생성된 기계적 동력(Mechanical Power)이 항상 유효한 차량 운동으로 변환되는 것은 아니다. 휠-지면 상호작용(Wheel-Ground Interaction) 과정에서 슬립(Slip), 변형(Deformation), 에너지 소산(Energy Dissipation)이 발생하기 때문이다. 이러한 메커니즘을 이해하는 것은 추진 효율(Propulsion Efficiency)을 평가하고 모터와 동력전달 장치를 선정하며 현실적인 이동 성능 한계(Mobility Performance Limits)를 설정하는 데 필수적이다.

접지력(Traction)은 구동 휠(Driven Wheel)과 이를 지지하는 지형 사이에서 전달되는 종방향 힘(Longitudinal Force)을 의미한다. 이상적인 구름 조건(Ideal Rolling Conditions)에서 휠은 접촉면에서 상당한 상대 운동 없이 차축 토크(Axle Torque)를 전진 추진력(Forward Propulsion)으로 변환한다. 실제로는 타이어 변형(Tire Deformation), 표면 불규칙성(Surface Irregularities), 변화하는 수직하중(Normal Loads)으로 인해 이론적인 휠 운동과 실제 차량 변위 사이에 차이가 발생한다. 이러한 차이는 가용 구동력(Available Driving Force)과 기계적 동력 전달 효율(Mechanical Power Transfer Efficiency)에 모두 영향을 미친다.

구동 휠에 전달되는 기계적 동력은 P_wheel = T_wheel × ω로 표현된다. 여기서 T_wheel은 차축 토크(Axle Torque), ω는 휠 각속도(Wheel Angular Velocity)를 의미한다. 유효 종방향 추진 동력(Useful Longitudinal Propulsion Power)은 P_tractive = F_x × v로 근사할 수 있으며, F_x는 차량에 전달되는 순 종방향 힘(Net Longitudinal Force), v는 차량 속도(Vehicle Speed)를 의미한다. 휠 회전 에너지(Wheel Rotational Energy)와 과도 에너지 저장(Transient Energy Storage)을 적절하게 고려하면 두 동력의 차이는 슬립 관련 에너지 소산과 기타 접촉 효과를 반영한다.

종방향 휠 슬립(Longitudinal Wheel Slip)은 휠 원주속도(Wheel Circumferential Speed)와 실제 차량 속도를 비교하여 특성화할 수 있다. 구동 주행(Powered Driving) 중 일반적으로 사용되는 슬립률(Slip Ratio)의 정의는 s = (rω − v)/max(\|rω\|, ε)이다. 여기서 r은 유효 구름 반경(Effective Rolling Radius), ε는 작은 정규화 값(Regularization Value)을 의미한다. 이상적인 구름 조건에서는 슬립이 0에 가까워진다. 양의 슬립은 휠 원주속도가 차량 속도를 초과한다는 의미이며, 큰 슬립 값은 일반적으로 비효율적인 추진과 지형 교란(Terrain Disturbance)의 증가를 나타낸다.

슬립률 정의(Slip Ratio Definition)는 특히 영속도(Zero Speed) 부근에서 가속 및 제동 적용 방식에 따라 달라진다. 일부 수식은 차량 속도를 기준으로 정규화하고, 다른 수식은 휠 원주속도 또는 결합된 기준속도(Combined Reference Velocity)를 사용한다. 따라서 측정된 슬립 값은 항상 선택한 정의에 따라 해석해야 한다. 저속 로봇 플랫폼(Low-Speed Robotic Platform)에서는 출발, 정지 및 주행 방향 전환 과정에서 수치 오차(Numerical Error)가 커질 수 있으므로 정규화와 신뢰성 있는 차량 속도 추정(Vehicle Velocity Estimation)이 특히 중요하다.

단순화된 접지 효율(Traction Efficiency)은 두 동력이 모두 양수이고 서로 일치하는 정상 운전 조건(Steady Operating Conditions)에서 평가되는 경우 η_traction = P_tractive/P_wheel로 정의할 수 있다. 이 비율은 휠 입력 동력(Wheel Input Power)이 종방향 차량 추진에 얼마나 효과적으로 기여하는지를 설명한다. 그러나 이를 전체 동력전달계 효율(Overall Drivetrain Efficiency)과 혼동해서는 안 된다. 전체 효율에는 전기적 변환(Electrical Conversion), 모터 동손(Motor Copper Losses), 자기 손실(Magnetic Losses), 감속기 마찰(Gearbox Friction), 베어링(Bearings), 보조 전력 소비(Auxiliary Power Consumption)가 추가로 포함되기 때문이다.

유효 반경이 거의 일정한 단순화된 구동 휠에서는 차축 토크가 종방향 접촉 모멘트(Longitudinal Contact Moment)와 대략적인 평형을 이룬다고 가정할 때 슬립 관련 동력 차이를 P_slip = F_x × (rω − v)로 추정할 수 있다. 이 식은 준정상 조건(Quasi-Steady Conditions)에서 가장 유용하며, 모든 타이어 변형 또는 토양 에너지 소산 메커니즘을 독립적으로 설명하지는 못한다. 급가속 중에는 휠 회전 관성(Wheel Rotational Inertia)과 과도 접촉 에너지(Transient Contact Energy)도 동력 수지(Power Balance)에 포함해야 한다.

단단한 노면(Firm Surface)에서 타이어 슬립 손실(Tire Slip Losses)은 접촉 패치(Contact Patch) 내부의 국부 변형(Local Deformation)과 상대 운동(Relative Motion)으로 발생한다. 휠이 정상적으로 구르는 것처럼 보이더라도 트레드 요소(Tread Elements)는 탄성 변형(Elastic Deformation), 미세 슬립(Microslip), 히스테리시스(Hysteresis)를 경험한다. 이러한 효과는 열을 발생시키고 구름 저항(Rolling Resistance)에 기여한다. 타이어 강성(Tire Stiffness), 고무 배합 특성(Compound Properties), 공기압(Inflation Pressure), 트레드 형상(Tread Geometry), 표면 질감(Surface Texture)은 에너지 손실과 구동 토크가 유효 접지력으로 변환되는 효율에 영향을 미친다.

연약 지형(Soft Terrain)에서는 추진 에너지 수지(Propulsion Energy Balance)를 지배할 수 있는 추가적인 메커니즘이 발생한다. 토양 다짐(Soil Compaction), 바퀴 자국 형성(Rut Formation), 불도징 저항(Bulldozing Resistance), 전단 변형(Shear Deformation)은 전진 운동에 직접 기여하지 않는 기계적 에너지를 소비한다. 휠 슬립이 증가하면 추가 접지력을 생성하기보다 토양 입자가 이동할 수 있다. 이로 인한 효율 손실은 특히 느슨한 모래, 젖은 토양, 진흙 또는 변형성이 높은 지면에서 상당히 커질 수 있다.

슬립과 접지력 사이의 관계는 비선형적(Nonlinear)이며 지형 특성에 크게 의존한다. 많은 노면에서 종방향 힘은 타이어 또는 토양의 전단 변형이 필요한 구동 저항을 형성하기 때문에 초기에는 슬립 증가에 따라 증가한다. 그러나 특정 운전 영역을 초과하면 추가적인 슬립에 따른 접지력 증가 효과가 감소하거나 가용 구동력이 오히려 줄어들 수 있다. 최대 접지력(Maximum Traction)에 대응하는 슬립률은 보편적으로 일정하지 않으며, 적절한 타이어-지면 시험(Tire-Ground Testing)이나 검증된 접촉 모델(Validated Contact Model)을 통해 식별해야 한다.

수직하중(Normal Load)은 가용 접지력과 에너지 소산에 모두 영향을 미친다. 단순화된 마찰 제한 모델(Friction-Limited Model)에서 최대 종방향 힘은 F_x,max = μ × N으로 표현된다. 여기서 μ는 유효 마찰계수(Effective Friction Coefficient), N은 휠 수직하중을 의미한다. 그러나 이러한 근사식은 하중에 민감한 타이어 거동(Load-Sensitive Tire Behavior)이나 변형 가능한 토양 역학(Deformable Soil Mechanics)을 완전히 설명하지 못한다. 수직하중 증가는 절대적인 접지력을 향상시킬 수 있지만, 동시에 침하(Sinkage), 구름 저항, 접촉 변형 및 동력전달계 하중을 증가시킬 수 있다.

휠 반경(Wheel Radius)은 토크, 각속도, 접촉 형상(Contact Geometry), 지형 변형(Terrain Deformation)에 영향을 미침으로써 접지 동력을 변화시킨다. 특정 종방향 힘을 생성할 때 큰 휠은 더 높은 차축 토크를 요구하지만, 동일한 차량 속도에서 각속도는 낮아진다. 이상적인 구름 조건에서는 이러한 변화가 기계적 동력을 대략 일정하게 유지한다. 그러나 실제 지형에서는 휠 반경이 침하, 장애물 상호작용(Obstacle Interaction), 타이어 처짐(Tire Deflection), 슬립 거동에 영향을 주어 실제 추진 효율을 변화시킬 수 있다.

휠 폭(Wheel Width)과 타이어 구조(Tire Construction) 역시 접촉 압력(Contact Pressure)과 전단력 분포(Shear Force Distribution)를 변화시켜 슬립 손실에 영향을 미친다. 넓은 타이어는 적절한 조건에서 평균 접지압(Average Ground Pressure)을 낮추어 연약 지형의 침하를 제한할 수 있다. 그러나 다른 노면에서는 폭 증가가 구름 저항, 조향 스크럽(Steering Scrub), 접촉 변형을 증가시킬 수 있다. 따라서 효과적인 타이어 선정(Tire Selection)에서는 접지력, 접지압, 구름 손실(Rolling Losses), 내구성(Durability), 예상 운용 환경(Expected Operating Environment) 사이의 균형을 고려해야 한다.

다륜 동력전달계(Multiwheel Drivetrain)에서는 개별 휠이 서로 다른 슬립률과 수직하중으로 운전될 수 있으므로 추가적인 복잡성이 발생한다. 불균일한 지형을 통과하는 동안 일부 휠은 효과적인 추진력을 제공하지만, 다른 휠은 과도한 공회전(Excessive Spinning)으로 동력을 소비할 수 있다. 동일한 토크 명령(Equal Torque Commands)이 반드시 동일한 유효 접지력(Useful Tractive Force)을 생성하는 것은 아니다. 독립 휠 제어(Independent Wheel Control)와 접촉 상태 인식 토크 배분(Contact-Aware Torque Allocation)은 충분한 하중과 유리한 접지 조건을 가진 휠에 추진력을 배분하여 낭비되는 에너지를 줄일 수 있다.

4륜 및 6륜 로봇 플랫폼(Four-Wheel and Six-Wheel Robotic Platforms)은 서스펜션 형상과 구동 구성(Drive Configuration)에 따라 서로 다른 동력 손실 특성을 나타낼 수 있다. 구동 휠 수가 증가하면 접촉 연속성(Contact Continuity)이 향상되고 구동력을 분산할 수 있지만, 기계적 마찰(Mechanical Friction), 회전 관성(Rotating Inertia), 잠재적인 구동계 상호작용(Driveline Interactions)도 증가한다. 스키드 조향(Skid Steering)에서는 종방향 슬립이 크지 않더라도 횡방향 타이어 스크럽(Lateral Tire Scrub)으로 상당한 에너지 손실이 발생할 수 있다. 따라서 전체 이동 효율(Overall Mobility Efficiency)에는 종방향 손실과 조향 관련 에너지 소산을 모두 포함해야 한다.

모터 및 동력전달 효율(Motor and Transmission Efficiency)은 접지 손실(Traction Losses)과 상호작용하여 전체 추진 에너지 소비량(Total Propulsion Energy Consumption)을 결정한다. 전기적 효율이 최적인 운전점(Electrical Efficiency Optimum) 부근에서 작동하는 동력전달계라도 과도한 휠 슬립이 발생하면 상당한 에너지를 낭비할 수 있다. 반대로 슬립을 줄이는 접지력 제어(Traction Control)는 토크 재분배(Torque Redistribution)나 모터 운전점(Motor Operating Point)의 변경을 요구할 수 있다. 따라서 시스템 최적화(System Optimization)에서는 전기 효율, 기계적 동력전달 손실, 휠-지면 동력 변환(Wheel-Ground Power Conversion)을 독립적인 목표로 취급하지 않고 함께 평가해야 한다.

슬립 인식 제어(Slip-Aware Control)는 추정된 지형 조건과 차량 운동에 따라 휠 토크를 조절함으로써 추진 효율을 향상시킬 수 있다. 휠 엔코더(Wheel Encoder)는 회전속도를 제공하며, 관성 센서(Inertial Sensor), 시각 주행거리계(Visual Odometry), 위성항법시스템(Global Navigation Satellite System, GNSS), 위치 추정 시스템(Localization System)은 차량 속도를 추정할 수 있다. 이러한 측정값을 비교하면 제어기가 과도한 휠 공회전을 식별할 수 있다. 이후 토크 제한(Torque Limiting), 적응형 슬립 목표(Adaptive Slip Targets), 협조 휠 속도 제어(Coordinated Wheel-Speed Control)를 통해 필요한 이동 성능을 유지하면서 불필요한 에너지 소산을 줄일 수 있다.

차량 속도 측정이 불확실하거나 휠 접촉 조건이 빠르게 변화하는 경우 신뢰성 있는 슬립 추정(Reliable Slip Estimation)이 어려워진다. 위치 추정 드리프트(Localization Drift), 센서 지연(Sensor Latency), 타이어 변형, 저속 수치 민감도(Low-Speed Numerical Sensitivity)는 계산된 슬립률을 왜곡할 수 있다. 견고한 구현(Robust Implementation)에서는 동기화된 측정(Synchronized Measurements), 불확실성 처리(Uncertainty Handling), 적절한 필터링(Filtering)을 포함해야 한다. 잘못된 제어 응답을 방지하기 위해 슬립 추정값은 모터 전류, 휠 가속도, 지형 분류(Terrain Classification), 추정 수직하중과 함께 해석해야 한다.

실용적인 에너지 모델(Energy Model)은 모터 전기 입력(Motor Electrical Input), 기계적 차축 출력(Mechanical Axle Output), 유효 추진 동력(Useful Propulsion Power), 지형 관련 손실(Terrain-Related Losses)을 구분해야 한다. 이러한 구분을 통해 낮은 임무 효율(Mission Efficiency)의 원인이 모터 운전, 동력전달 마찰, 과도한 휠 슬립 또는 높은 지형 저항 중 어디에서 발생하는지 식별할 수 있다. 정상 운동(Steady Motion)에서는 동력 측정값을 시간에 대해 적분하여 에너지 소비량을 추정할 수 있으며, 거리 정규화 지표(Distance-Normalized Metrics)는 서로 다른 지형과 동력전달계 구성을 비교하는 유용한 기준을 제공한다.

시뮬레이션(Simulation)은 휠 크기, 차량 질량, 지형 종류 및 제어 전략에 따른 접지 동력과 슬립 손실을 분석할 수 있다. 단순화된 종방향 모델(Longitudinal Model)은 초기 추정값을 제공하며, 지형역학(Terramechanics) 및 다물체 시뮬레이션(Multibody Simulation)은 토양 변형, 휠 하중 및 동적 접촉 거동(Dynamic Contact Behavior)을 표현한다. 매개변수 변화 분석(Parameter Sweep)은 모터 토크를 추가로 증가시켜도 차량 운동의 개선 효과가 작은 운전 영역을 식별할 수 있다. 이러한 결과는 동력전달계 용량 산정(Drivetrain Sizing)과 지형 인식 제어(Terrain-Aware Control) 개발을 지원한다.

실험적 검증(Experimental Validation)에서는 휠 토크 또는 모터 전류, 휠 각속도, 차량 속도, 지형 조건 및 전력 소비량을 측정해야 한다. 통제된 시험(Controlled Test)을 통해 서로 다른 슬립률, 적재하중(Payload), 명령 속도(Commanded Speed)에서 에너지 사용량을 비교할 수 있다. 연약 지형에서는 바퀴 자국 깊이(Rut Depth)와 휠 침하(Wheel Sinkage)가 에너지 소산을 나타내는 추가적인 근거를 제공한다. 수분, 토양 다짐 정도, 타이어 온도 및 표면 변동성(Surface Variability)이 측정 결과에 상당한 영향을 미칠 수 있으므로 반복 시험이 필요하다.

궁극적으로 접지 동력 공학(Traction Power Engineering)은 전기적 손실(Electrical Losses), 기계적 손실(Mechanical Losses), 지형 유발 손실(Terrain-Induced Losses)을 최소화하면서 유효한 차량 운동(Useful Vehicle Motion)을 극대화하는 것을 목표로 한다. 휠-지면 상호작용이 불리한 경우 높은 가용 모터 토크(Available Motor Torque)만으로 효율적인 추진을 보장할 수 없다. 슬립 거동, 접지력 한계(Traction Limits), 에너지 변환(Energy Conversion)에 대한 검증된 이해는 효율적인 동력전달계 선정, 적응형 토크 제어(Adaptive Torque Control) 개발, 지형 대응 자율로봇(Terrain-Capable Autonomous Robot)의 현실적인 이동 성능 영역(Mobility Performance Envelope) 설정을 위한 기초를 제공한다.

## 04.05 Motor Torque Speed Envelope

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

모터 토크-속도 작동 영역(Motor Torque-Speed Envelope)은 전기 구동 모터(Electric Drive Motor)가 사용 가능한 회전속도 범위에서 발휘할 수 있는 운전 능력을 정의한다. 지형 대응 자율이동로봇(Terrain-Capable Autonomous Mobile Robot)에서 이 작동 영역은 동력전달계(Drivetrain)가 출발, 가속, 장애물 등판, 경사면 주행 및 지속적인 이동에 필요한 충분한 토크를 제공할 수 있는지를 결정한다. 따라서 모터 선정에서는 단일 정격 토크(Rated Torque)나 최대 출력(Maximum Power) 값에만 의존하지 않고 전체 토크-속도 관계(Torque-Speed Relationship)를 고려해야 한다.

전기모터 성능은 일반적으로 정토크 운전 영역(Constant-Torque Operating Region)과 정출력 운전 영역(Constant-Power Operating Region)으로 구분된다. 정토크 영역에서는 전류 및 열적 한계(Current and Thermal Limits) 내에서 회전속도가 증가하더라도 모터가 거의 일정한 토크를 유지할 수 있다. 기준속도(Base Speed)를 초과하면 전압 제약(Voltage Constraints)이 지배적으로 작용하면서 가용 토크(Available Torque)가 일반적으로 감소한다. 이러한 전환으로 회전속도가 증가할수록 토크가 감소하는 정출력 영역이 형성된다.

모터의 기계적 출력(Mechanical Motor Power)은 P = T × ω로 표현되며, 여기서 T는 축 토크(Shaft Torque), ω는 각속도(Angular Velocity)를 의미한다. 회전속도를 분당 회전수(Revolutions Per Minute, RPM)로 표현하는 경우 출력은 P = 2π × n × T / 60으로 계산할 수 있다. 이러한 관계는 저속에서 높은 토크를 발생시키는 모터라도 기계적 출력은 상대적으로 작을 수 있음을 설명한다. 반대로 고속 운전에서는 가용 토크가 감소하더라도 상당한 출력을 발생시킬 수 있다.

연속 토크 작동 영역(Continuous Torque Envelope)은 정의된 냉각 조건(Cooling Conditions)과 주변 환경 조건(Ambient Conditions)에서 지정된 열적 한계(Thermal Limits)를 초과하지 않고 모터가 지속적으로 발생시킬 수 있는 토크를 나타낸다. 연속 운전 능력은 권선 온도(Winding Temperature), 모터 구조(Motor Construction), 냉각 효과(Cooling Effectiveness), 운전 회전속도에 따라 달라진다. 강제 냉각(Forced Cooling) 조건에서 연속 운전 정격을 받은 모터라도 밀폐된 로봇 차체(Sealed Robotic Chassis)에 설치하면 제공 가능한 토크가 상당히 감소할 수 있다. 따라서 실제 설치 조건을 사용 가능한 작동 영역에 반영해야 한다.

최대 토크 능력(Peak Torque Capability)은 가속, 장애물 접촉 또는 복구 기동(Recovery Maneuver) 중 제한된 시간 동안 사용할 수 있는 높은 토크를 의미한다. 최대 토크는 일반적으로 인버터 전류 용량(Inverter Current Capacity), 자기 포화(Magnetic Saturation), 기계적 강도(Mechanical Strength), 허용 열 축적(Allowable Thermal Accumulation)에 의해 제한된다. 허용 지속시간(Permissible Duration)은 초기 온도와 이전 운전 이력(Operating History)에 따라 달라질 수 있다. 따라서 최대 토크는 무기한 사용할 수 있는 성능 정격이 아니라 시간 의존적 능력(Time-Dependent Capability)으로 취급해야 한다.

모터 토크-속도 작동 영역은 선정된 감속비(Gearbox Ratio)와 함께 해석해야 한다. 감속비를 G, 동력전달 효율(Transmission Efficiency)을 η라고 하면 휠 토크는 T_wheel = T_motor × G × η로 근사할 수 있으며, 휠 각속도는 ω_wheel = ω_motor / G로 표현된다. 감속비를 증가시키면 가용 휠 토크(Available Wheel Torque)가 증가하지만 최대 휠 속도(Maximum Wheel Speed)는 감소한다. 따라서 기어 선정(Gear Selection)은 추가적인 기계적 출력을 생성하지 않으면서 사용 가능한 휠 토크-속도 작동 영역을 변화시킨다.

지형 이동성(Terrain Mobility)은 토크-속도 작동 영역 내에서 서로 다른 운전점(Operating Points)을 요구한다. 저속 장애물 등판(Low-Speed Obstacle Climbing)에서는 비교적 낮은 회전속도에서 높은 토크가 필요하지만, 정상 순항(Normal Cruising)에서는 장시간에 걸쳐 중간 수준의 토크가 요구된다. 가속 과정에서는 과도 토크 요구(Transient Torque Demand)가 발생하며, 급경사면에서는 지속적인 고토크(Sustained High Torque)가 필요할 수 있다. 적합한 모터는 연속 운전 한계 또는 허용 최대 운전 한계를 반복적으로 초과하지 않으면서 이러한 운전점을 수용할 수 있어야 한다.

실용적인 동력전달계 평가(Drivetrain Assessment)는 차량 수준의 요구조건(Vehicle-Level Requirements)을 모터 운전점으로 변환하는 과정에서 시작된다. 요구 휠 토크(Required Wheel Torque)는 구름 저항(Rolling Resistance), 경사 저항(Grade Resistance), 가속 및 지형 상호작용(Terrain Interaction)을 기반으로 결정된다. 휠 속도는 차량 속도(Vehicle Velocity)와 유효 구름 반경(Effective Rolling Radius)으로부터 계산된다. 이후 감속비와 효율을 통해 이러한 값을 변환하여 모터 토크와 회전속도를 추정한다. 이렇게 도출된 운전점은 제조사가 제공하는 성능 작동 영역(Performance Envelope)과 직접 비교할 수 있다.

모터 전류(Motor Current)는 많은 전기 구동 시스템(Electric Drive System)에서 토크 발생과 밀접하게 관련된다. 영구자석 동기모터(Permanent Magnet Synchronous Motor, PMSM)의 경우 전자기 토크(Electromagnetic Torque)는 일반적으로 모터의 전자기적 특성(Electromagnetic Characteristics)을 통해 토크 생성 전류(Torque-Producing Current)와 연관된다. 단순화된 관계식은 T ≈ Kt × I이며, 여기서 Kt는 적절한 토크 상수(Torque Constant)를 의미한다. 실제 거동은 전류 정의(Current Definition), 자기 포화, 온도 및 제어 전략(Control Strategy)에 따라 달라지므로 제조사별 모터 매개변수(Motor Parameters)를 사용해야 한다.

모터 회전속도가 증가할수록 전압 한계(Voltage Limits)의 중요성이 커진다. 역기전력(Back Electromotive Force)은 회전속도에 따라 증가하여 권선 전류(Winding Current)를 조절하는 데 사용할 수 있는 전압을 감소시킨다. 인버터가 전압 한계에 접근하면 제어기는 도달 가능한 회전속도를 확장하기 위해 약계자 운전 영역(Field-Weakening Operating Region)에 진입할 수 있다. 약계자 제어(Field Weakening)는 일반적으로 가용 토크를 감소시키고 전기적 손실(Electrical Losses)을 증가시킬 수 있다. 따라서 고속 운전 능력(High-Speed Capability)은 효율과 열적 제약을 함께 고려하여 평가해야 한다.

모터 효율(Motor Efficiency)은 전기적 및 기계적 손실이 운전 조건에 따라 달라지므로 토크-속도 작동 영역 전체에서 변화한다. 동손(Copper Losses)은 권선 전류가 증가할수록 커지며, 철손(Iron Losses), 마찰(Friction), 풍손(Windage)은 서로 다른 속도 의존 특성을 나타낸다. 최고 효율 영역(Highest Efficiency Region)이 반드시 최대 토크 또는 최대 출력 운전점과 일치하는 것은 아니다. 따라서 동력전달계 설계에서는 극한 운전 조건만 최적화하기보다 로봇이 대부분의 운전시간을 소비하는 영역을 고려해야 한다.

반복적인 저속 고토크 운전(Repeated Low-Speed High-Torque Operation)은 모터 열 관리(Motor Thermal Management)에 특히 높은 부담을 줄 수 있다. 높은 전류는 기계적 출력이 상대적으로 낮더라도 상당한 권선 손실(Winding Losses)을 발생시킨다. 일부 모터는 특히 환기 성능이 축 회전에 의존하는 경우 저속에서 냉각 효과가 감소한다. 따라서 저속 장애물 극복을 수행하는 실외 로봇(Outdoor Robot)에서는 광고된 최대 모터 출력보다 연속 저속 토크 능력(Continuous Low-Speed Torque Capability)이 더 중요할 수 있다.

열적 정격 저감(Thermal Derating)은 모터와 인버터의 온도가 증가함에 따라 사용 가능한 토크-속도 작동 영역을 변화시킨다. 제어기는 권선(Windings), 반도체 소자(Semiconductor Devices), 영구자석(Permanent Magnets)을 과도한 온도로부터 보호하기 위해 허용 전류를 감소시킬 수 있다. 이러한 감소는 장시간 등판 또는 반복적인 가속 과정에서 발생할 수 있다. 특히 높은 주변 온도(High Ambient Temperature)나 밀폐된 설치 환경에서는 현실적인 열적 정격 저감 이후에도 충분한 동력전달계 성능을 유지해야 한다.

배터리 전압(Battery Voltage)과 전원 공급 특성(Electrical Supply Characteristics) 역시 실제 모터 운전 영역에 영향을 미친다. 높은 전류 요구조건에서 발생하는 전압 강하(Voltage Sag)는 고속 영역의 가용 토크를 감소시키고 전압 제한 운전(Voltage-Limited Operation)으로 전환되는 지점을 변화시킬 수 있다. 배터리 충전 상태(State of Charge, SOC), 내부저항(Internal Resistance), 케이블 손실(Cable Losses), 인버터 제한(Inverter Limits)은 모터에 공급되는 전압에 영향을 미친다. 따라서 토크-속도 능력은 공칭 배터리 전압(Nominal Battery Voltage)만이 아니라 대표적인 최소 운전 전압(Minimum Operating Voltage) 조건에서도 평가해야 한다.

다륜 로봇 플랫폼(Multiwheel Robotic Platform)에서는 개별 휠의 모터 운전점이 상당히 다를 수 있다. 선회(Turning), 장애물 통과(Obstacle Traversal), 불균일 지형 주행(Uneven-Terrain Driving) 중에는 각 휠이 서로 다른 회전속도, 하중 및 접지 조건(Traction Conditions)을 경험한다. 독립 휠 구동(Independent Wheel Drive)은 국부적인 요구조건에 따라 토크를 배분할 수 있지만, 동시에 불균등한 열 부하(Unequal Thermal Loading)를 발생시킨다. 따라서 모터 용량 산정(Motor Sizing)과 제어에서는 모든 구동계가 동일하게 운전된다고 가정하지 않고 가장 높은 부하가 발생하는 휠별 듀티 사이클(Wheel-Specific Duty Cycle)을 고려해야 한다.

회생 제동(Regenerative Braking)은 모터가 회전 운동에 반대되는 토크를 발생시키는 추가적인 운전 영역을 형성한다. 가용 제동 토크-속도 작동 영역(Braking Torque-Speed Envelope)은 인버터 제한, 배터리 충전 수용 능력(Battery Charge Acceptance), 제어 제한(Control Restrictions)에 따라 추진 작동 영역(Propulsion Envelope)과 다를 수 있다. 저속에서는 회생 제동 능력이 감소하여 대체 제동 방식(Alternative Braking Methods)이 필요할 수 있다. 따라서 완전한 동력전달계 평가에서는 관련 속도 범위 전체에 걸쳐 양의 추진 토크(Positive Propulsion Torque)와 음의 제동 토크(Negative Braking Torque)를 모두 검토해야 한다.

대표적인 토크-속도 평가(Torque-Speed Evaluation)에는 정상 순항, 최대 가속(Maximum Acceleration), 지속적인 경사면 등판(Sustained Slope Climbing), 장애물 극복(Obstacle Negotiation), 제어된 내리막 주행(Controlled Descent)이 포함되어야 한다. 각 조건은 서로 다른 토크, 회전속도 및 운전 지속시간(Operating Duration)의 조합을 형성한다. 단시간 운전 상황은 최대 허용 한계(Peak Limits)를 기준으로 확인해야 하며, 지속 운전 조건은 연속 정격(Continuous Ratings) 내에 있어야 한다. 반복적인 운전 상황에서는 개별 토크 피크가 모터의 방열 능력보다 빠르게 열을 축적할 수 있으므로 추가적인 열 분석(Thermal Analysis)이 필요하다.

모터 선정(Motor Selection)에서는 전자기적 토크 능력(Electromagnetic Torque Capability) 이외의 기계적 한계(Mechanical Limits)도 고려해야 한다. 최대 축 회전속도(Maximum Shaft Speed), 베어링 하중(Bearing Loads), 회전자 구조 건전성(Rotor Integrity), 커플링 강도(Coupling Strength), 감속기 입력 정격(Gearbox Input Ratings)은 사용 가능한 운전 영역을 제한할 수 있다. 모터가 특정 토크-속도 조합을 전기적으로 생성할 수 있더라도 연결된 동력전달 장치(Transmission)가 이를 안전하게 지지하지 못할 수 있다. 따라서 최종 허용 운전 영역(Final Allowable Envelope)은 전체 구동 조립체(Drive Assembly)의 복합적인 한계를 반영해야 한다.

시뮬레이션(Simulation)은 후보 모터(Candidate Motor)가 임무 수준의 이동성 요구조건(Mission-Level Mobility Requirements)을 충족하는지 체계적으로 평가하는 방법을 제공한다. 차량 동역학 모델(Vehicle Dynamics Model)은 시간에 따른 휠 토크와 회전속도 이력(Time Histories)을 생성하며, 이를 모터 운전 궤적(Motor Operating Trajectories)으로 변환할 수 있다. 이러한 궤적을 연속 및 최대 작동 영역과 비교하면서 전기적 손실과 온도 변화(Temperature Evolution)를 추정할 수 있다. 휠 반경, 감속비, 적재하중(Payload), 지형 저항(Terrain Resistance)에 대한 매개변수 연구(Parameter Studies)는 합리적인 모터 선정을 지원한다.

실험적 검증(Experimental Validation)에서는 대표적인 부하 조건에서 모터 전류, 전압, 회전속도, 추정 또는 측정 토크, 온도를 측정해야 한다. 동력계 시험(Dynamometer Testing)은 통제된 토크-속도 특성을 확인할 수 있으며, 차량 시험(Vehicle Testing)은 실제 설치 조건에 따른 영향을 파악할 수 있다. 반복적인 등판 및 가속 시험은 열적 정격 저감과 인버터 제한을 식별하는 데 특히 유용하다. 측정 결과는 제조사 데이터(Manufacturer Data) 및 시뮬레이션 예측(Simulation Predictions)과 비교해야 한다.

유용한 모터 선정 여유도(Motor Selection Margin)는 지형 저항, 적재하중 분포(Payload Distribution), 감속기 효율, 냉각 조건 및 배터리 전압의 불확실성을 고려해야 한다. 여유도는 최대 토크에만 적용하지 않고 관련 토크-속도 운전점에서 평가해야 한다. 과도한 용량 선정(Oversizing)은 질량, 비용 및 에너지 소비를 증가시킬 수 있으며, 부족한 여유도(Insufficient Margin)는 열적 차단(Thermal Shutdown)이나 이동 능력 상실(Loss of Mobility)을 초래할 수 있다. 균형 잡힌 선정(Balanced Selection)을 위해서는 성능 예비 용량(Performance Reserve)과 현실적인 임무 효율(Mission Efficiency)을 함께 고려해야 한다.

궁극적으로 모터 토크-속도 작동 영역(Motor Torque-Speed Envelope)은 차량 이동성 요구조건(Vehicle Mobility Requirements)을 전기 구동 능력(Electrical Drive Capability) 및 기계적 동력전달 설계(Mechanical Transmission Design)와 연결한다. 성공적인 동력전달계 공학(Drivetrain Engineering)을 위해서는 충분한 저속 토크(Low-Speed Torque), 적절한 순항 속도(Cruising Speed), 지속 가능한 열적 성능(Sustainable Thermal Performance), 신뢰성 있는 과도 과부하 능력(Transient Overload Capacity)이 필요하다. 검증된 모터 한계(Validated Motor Limits)를 기준으로 전체 운전 궤적을 평가하면 불필요한 과대 선정이나 허용할 수 없는 신뢰성 위험(Reliability Risks) 없이 까다로운 지형 이동성을 지원하는 동력전달계 구성을 확립할 수 있다.

## 04.06 Gear Ratio and Transmission Efficiency

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

감속비(Gear Ratio)와 동력전달 효율(Transmission Efficiency)은 지형 대응 자율이동로봇(Terrain-Capable Autonomous Mobile Robot)의 동력전달계(Drivetrain) 설계에서 기본적인 매개변수이다. 동력전달 장치(Transmission)는 모터의 회전속도와 토크를 휠에서 요구되는 기계적 특성으로 변환한다. 적절한 감속비를 선정하는 것은 차량이 가속하고, 경사면을 등판하며, 장애물을 극복하고, 요구 순항 속도(Cruising Speed)를 유지할 수 있는지를 결정한다. 동력전달 효율은 모터 출력 중 실제 추진에 사용할 수 있는 동력이 얼마나 남는지를 결정한다.

기어 감속비(Gear Reduction Ratio)는 모터축 회전속도(Motor Shaft Speed)와 출력축 회전속도(Output Shaft Speed) 사이의 관계를 나타낸다. 감속비를 G라고 하면 감속기 출력축(Gearbox Output Shaft)이 휠 차축(Wheel Axle)에 직접 연결된다는 가정에서 G = ω_motor / ω_wheel로 표현된다. 감속비가 커질수록 휠 회전속도는 감소하지만 가용 출력 토크(Available Output Torque)는 증가한다. 이러한 기계적 변환(Mechanical Transformation)을 통해 상대적으로 고속으로 회전하는 전기모터(Electric Motor)가 저속 고토크 로봇 휠(Low-Speed High-Torque Robotic Wheel)을 구동할 수 있다.

이상적인 무손실 조건(Ideal Lossless Conditions)에서 감속기의 출력 토크는 T_wheel = T_motor × G로 표현된다. 실제 동력전달 장치에서는 마찰과 기타 손실이 발생하므로 실용적인 관계식은 T_wheel = T_motor × G × η가 되며, 여기서 η는 정방향 동력전달 효율(Forward Transmission Efficiency)을 의미한다. 이 식은 가용 휠 토크(Available Wheel Torque)를 추정하는 초기 방법을 제공하지만, 효율은 관련 회전속도, 하중, 온도 및 윤활 조건(Lubrication Conditions)에서 평가해야 한다.

동력전달 효율은 정상 운전 조건(Steady Operating Conditions)에서 기계적 출력 동력(Mechanical Output Power)과 입력 동력(Mechanical Input Power)의 비율인 η = P_output / P_input으로 표현할 수 있다. 기계적 동력은 토크와 각속도(Angular Velocity)의 곱이므로 감속기 효율(Gearbox Efficiency)은 모터 토크와 휠 토크 사이의 관계에 직접적인 영향을 미친다. 입력 동력과 출력 동력의 차이는 기어 마찰(Gear Friction), 베어링 손실(Bearing Losses), 윤활유 교반(Lubricant Agitation), 씰 저항(Seal Drag) 및 기타 기계적 메커니즘을 통해 소산된다.

감속비 선정(Gear Ratio Selection)에서는 휠 토크와 최대 차량 속도(Maximum Vehicle Speed) 사이의 균형을 고려해야 한다. 높은 감속비는 저속 토크 증폭(Low-Speed Torque Multiplication)을 향상시키지만, 특정 모터 회전속도에서 도달할 수 있는 휠 속도를 감소시킨다. 낮은 감속비는 더 높은 차량 속도를 허용하지만 동일한 휠 구동력(Wheel Driving Force)을 생성하기 위해 더 큰 모터 토크를 요구한다. 적절한 감속비는 지형 저항(Terrain Resistance), 휠 반경(Wheel Radius), 차량 질량(Vehicle Mass), 가속 목표(Acceleration Targets) 및 의도한 운전 속도 범위에 따라 결정된다.

요구 휠 각속도(Required Wheel Angular Velocity)는 슬립이 거의 없는 조건(Approximately Slip-Free Conditions)에서 ω_wheel = v / r로 추정할 수 있으며, 여기서 v는 차량 속도(Vehicle Speed), r은 유효 구름 반경(Effective Rolling Radius)을 의미한다. 이에 대응하는 모터 회전속도는 ω_motor = G × v / r로 표현된다. 이 관계는 최대 차량 속도가 지정된 경우 감속비에 대한 실용적인 상한(Practical Upper Bound)을 설정한다. 최종 감속비를 선정하기 전에 모터 과속 한계(Motor Overspeed Limits)와 가용 토크-속도 작동 영역(Available Torque-Speed Envelope)을 확인해야 한다.

최소 감속비(Minimum Reduction Ratio)는 높은 부하가 요구되는 저속 운전 조건에 의해 제한될 수 있다. 장애물 등판(Obstacle Climbing), 급경사면(Steep Slopes), 최대 적재하중(Maximum Payload) 조건에서의 가속은 일반적인 순항보다 훨씬 높은 휠 토크를 요구할 수 있다. 모터는 감속기 손실을 고려한 후에도 필요한 차축 토크(Axle Torque)를 공급해야 한다. 감속비가 너무 작으면 모터의 정격 출력(Rated Power)이 충분해 보이더라도 허용 전류 한계(Allowable Current Limits) 또는 열적 한계(Thermal Limits)를 초과할 수 있다.

모터 토크-속도 특성(Motor Torque-Speed Characteristics)과 감속비는 독립적으로 평가하지 않고 함께 검토해야 한다. 선정된 감속비는 각 요구 휠 토크-속도 운전점(Wheel Torque-Speed Operating Point)을 대응하는 모터 운전점(Motor Operating Point)으로 변환한다. 이러한 운전점은 모터의 연속 운전 영역(Continuous Envelope)과 허용 최대 운전 영역(Permitted Peak Envelope) 내에 있어야 한다. 최대 등판 토크(Maximum Climbing Torque)를 충족하는 감속비라도 순항 중 모터 회전속도가 과도하게 증가하거나 정상 임무에서 효율이 낮아진다면 적절하지 않을 수 있다.

감속기 효율은 일반적으로 전체 운전 범위(Operating Range)에서 일정하지 않다. 저부하 조건에서는 베어링 마찰(Bearing Friction), 씰 저항 및 윤활유 손실(Lubricant Losses)이 전달 동력에서 상대적으로 큰 비중을 차지할 수 있다. 높은 하중에서는 기어 치면 접촉 마찰(Tooth Contact Friction)과 구조적 변형(Structural Deformation)이 더욱 중요해진다. 회전속도와 윤활유 온도(Lubricant Temperature) 역시 이러한 손실을 변화시킨다. 따라서 카탈로그에 제시된 단일 효율 값(Single Catalog Efficiency Value)이 실제 임무 에너지 소비량(Mission Energy Consumption)을 정확하게 나타내지 못할 수 있다.

서로 다른 동력전달 구조(Transmission Architectures)는 효율과 패키징 특성(Packaging Characteristics)에서 차이를 나타낸다. 평기어 감속기(Spur Gearbox)와 헬리컬 기어 감속기(Helical Gearbox)는 적절하게 설계하고 윤활하면 효율적인 토크 전달을 제공할 수 있다. 유성기어 감속기(Planetary Gearbox)는 소형 동축 구조(Compact Coaxial Arrangement)와 높은 감속 능력을 제공한다. 웜기어 감속기(Worm Gearbox)는 제한된 공간에서 큰 감속비를 구현할 수 있지만 상당한 미끄럼 마찰(Sliding Friction)이 발생할 수 있다. 구조 선정에서는 효율, 하중 용량(Load Capacity), 치수, 백래시(Backlash), 소음 및 유지보수 요구조건을 고려해야 한다.

다단 감속(Multistage Gear Reduction)에서는 동력이 여러 기계적 접촉부(Mechanical Interfaces)를 통과하므로 추가적인 손실이 발생한다. 각 단의 효율을 η_i라고 하면 서로 호환되는 운전 조건에서 전체 효율은 η_total = η_1 × η_2 × \... × η_n으로 근사할 수 있다. 개별 감속단(Reduction Stage)의 효율이 상대적으로 높더라도 누적 손실(Cumulative Losses)은 무시할 수 없는 수준이 될 수 있다. 따라서 설계자는 추가 감속단의 에너지 손실을 무시할 수 있다고 가정하지 않고 전체 동력전달 조립체(Transmission Assembly)를 평가해야 한다.

각 감속단의 효율이 0.96과 0.94인 2단 감속기(Two-Stage Gearbox)를 예로 들면, 결합 효율(Combined Efficiency)은 약 0.902이다. 모터가 1,000 W의 기계적 입력 동력을 제공하는 경우, 이러한 가정 조건에서 약 902 W가 출력축(Output Shaft)에 도달한다. 나머지 98 W는 동력전달 손실(Transmission Loss)이 된다. 이 사례는 효율 차이가 지속적인 차량 운전 중 배터리 에너지 소비(Battery Energy Consumption)와 열 관리(Thermal Management)에 모두 영향을 미칠 수 있음을 보여준다.

장시간 저속 등판(Prolonged Low-Speed Climbing)에서는 감속기 손실이 특히 중요해진다. 높은 전달 토크(Transmitted Torque)는 휠 회전속도가 상대적으로 낮더라도 상당한 기어 치면 접촉력(Tooth Contact Force)과 베어링 하중(Bearing Load)을 발생시킬 수 있다. 마찰 손실은 동력전달 장치 하우징(Transmission Housing) 내부에서 열을 발생시키고 윤활유 점도(Lubricant Viscosity)를 변화시킬 수 있다. 과도한 온도는 마모(Wear)를 가속하고 구성요소 수명(Component Life)을 감소시킬 수 있다. 따라서 연속 토크 정격(Continuous Torque Ratings)은 감속기의 열적 용량(Thermal Capacity) 및 실제 듀티 사이클(Duty Cycle)과 함께 평가해야 한다.

윤활(Lubrication)은 동력전달 효율, 내구성(Durability) 및 운전 온도(Operating Temperature)에 큰 영향을 미친다. 윤활유 점도는 접촉 표면 사이의 유막 형성(Film Formation)뿐 아니라 점성 저항(Viscous Drag)과 교반 손실(Churning Losses)에도 영향을 준다. 저온에서는 시동 중 저항이 증가할 수 있으며, 과도한 고온에서는 윤활유막 강도(Lubricant Film Strength)가 감소할 수 있다. 넓은 온도 범위에서 운용되는 실외 로봇(Outdoor Robot)에는 환경 조건과 예상 하중 프로파일(Load Profiles)에 적합한 윤활 시스템(Lubrication System)이 필요하다.

백래시(Backlash)와 비틀림 유연성(Torsional Compliance)은 정상상태 효율 방정식(Steady-State Efficiency Equations)으로 설명할 수 없는 동적 효과(Dynamic Effects)를 발생시킨다. 백래시는 토크 방향이 반전될 때 제한적인 자유 운동(Free Motion)을 발생시켜 기어 치면이 다시 맞물리는 순간 충격 하중(Impact Loads)을 유발할 수 있다. 비틀림 유연성은 급가속, 제동 또는 장애물 접촉 과정에서 진동(Oscillations)을 발생시킬 수 있다. 이러한 특성은 특히 독립 구동 로봇 플랫폼(Independently Driven Robotic Platform)의 위치 정확도(Positioning Accuracy), 휠 토크 제어(Wheel Torque Control), 진동 및 동력전달계 내구성에 영향을 미친다.

동력전달계가 회생 제동(Regenerative Braking)이나 제어된 내리막 주행(Controlled Descent)을 수행하는 경우 역방향 동력 흐름(Reverse Power Flow)을 고려해야 한다. 역구동(Backdriving) 중 기계적 효율은 접촉력과 마찰 메커니즘의 방향이 변화하므로 정방향 구동 효율(Forward-Drive Efficiency)과 다를 수 있다. 일부 동력전달 구성(Transmission Configurations)은 역구동에 상당한 저항을 나타낼 수 있다. 따라서 역구동 거동(Reverse-Drive Behavior)을 검증하지 않고 정방향 효율 가정을 적용하여 제동 토크(Braking Torque)와 정지 유지 능력(Holding Capability)을 계산해서는 안 된다.

동력전달 효율은 전력 소비(Electrical Power Consumption)와 유효 차량 추진력(Useful Vehicle Propulsion) 사이의 관계에도 영향을 미친다. 전체 동력전달계 효율(Overall Drivetrain Efficiency)에는 인버터(Inverter), 모터(Motor), 감속기(Gearbox), 베어링(Bearing) 및 휠-지면 동력 변환(Wheel-Ground Power Conversion) 손실이 포함된다. 효율이 높은 감속기라도 과도한 휠 슬립(Wheel Slip)이나 비효율적인 모터 운전(Motor Operation)을 보완할 수는 없다. 따라서 시스템 수준 최적화(System-Level Optimization)에서는 감속기 효율만 독립적으로 극대화하기보다 대표적인 지형 조건에서 전체 에너지 변환 경로(Energy Conversion Chain)를 평가해야 한다.

다륜 플랫폼(Multiwheel Platform)에서는 개별 구동 장치(Drive Unit)의 동력전달 손실을 신중하게 고려해야 한다. 4륜 및 6륜 로봇(Four-Wheel and Six-Wheel Robots)은 선회(Turning), 서스펜션 관절 운동(Suspension Articulation), 불균등한 휠 하중(Uneven Wheel Loading)으로 인해 서로 다른 토크-속도 운전점에서 모터를 작동시킬 수 있다. 따라서 동일한 감속기라도 같은 임무 중 서로 다른 효율과 온도를 나타낼 수 있다. 독립 구동 측정(Independent Drive Measurements)은 불균등한 하중을 식별하고 보다 효과적인 토크 배분(Torque Allocation)을 지원한다.

실용적인 감속비 선정 과정(Gear Ratio Selection Process)은 차량 질량, 휠 반경, 최대 속도, 등판 요구조건(Climbing Requirements) 및 가속 목표에서 시작된다. 이러한 요구조건은 휠 토크-속도 운전 범위(Wheel Torque-Speed Operating Range)를 설정한다. 이후 후보 감속비(Candidate Ratios)를 사용하여 동력전달 효율을 고려한 모터 토크와 회전속도를 계산한다. 실현 가능한 구성(Feasible Configurations)은 대표적인 운전 시나리오(Operating Scenarios) 전체에서 모터 한계(Motor Limits), 감속기 정격(Gearbox Ratings), 열적 제약(Thermal Constraints) 및 요구 성능 여유도(Performance Margins)를 충족해야 한다.

시뮬레이션(Simulation)은 실제 구현 전에 후보 동력전달 구성(Candidate Transmission Configurations)을 평가할 수 있다. 차량 동역학 모델(Vehicle Dynamics Model)은 휠 토크와 속도 요구조건을 생성하며, 모터 및 감속기 모델(Motor and Gearbox Models)은 기계적 손실과 열 부하(Thermal Loading)를 추정한다. 감속비, 휠 직경(Wheel Diameter), 적재하중(Payload), 지형 저항에 대한 매개변수 변화 분석(Parameter Sweep)은 성능 절충관계(Performance Tradeoffs)를 나타낸다. 임무 수준 에너지 계산(Mission-Level Energy Calculations)은 정상 운전 효율을 희생하지 않으면서 허용 가능한 등판 능력을 제공하는 감속비를 식별할 수 있다.

실험적 검증(Experimental Validation)에서는 대표적인 운전 조건에서 입력 및 출력 토크(Input and Output Torque), 회전속도(Rotational Speed), 전력(Electrical Power), 동력전달 장치 온도(Transmission Temperature)를 측정해야 한다. 동력계 시험(Dynamometer Tests)은 토크-속도 조합에 따른 효율 특성을 확인할 수 있으며, 차량 시험(Vehicle Tests)은 실제 설치 조건에 따른 영향을 파악할 수 있다. 반복적인 등판, 가속, 제동 및 저온 시동(Low-Temperature Startup) 시험은 예상하지 못한 손실을 식별하는 데 도움이 된다. 측정된 효율 맵(Efficiency Maps)은 시뮬레이션 모델과 설계 가정(Design Assumptions)을 개선하는 데 활용해야 한다.

동력전달 장치 선정(Transmission Selection)에서는 구조 강도(Structural Strength), 피로 수명(Fatigue Life), 밀봉 성능(Sealing), 충격 하중(Shock Loading), 유지보수 접근성(Maintenance Accessibility)도 고려해야 한다. 지형 충격(Terrain Impacts)은 공칭 추진 하중(Nominal Propulsion Loads)보다 상당히 높은 과도 토크 피크(Transient Torque Peaks)를 발생시킬 수 있다. 기어 치면(Gear Teeth), 베어링, 축(Shafts), 커플링(Couplings), 장착 구조물(Mounting Structures)은 허용할 수 없는 손상이나 영구 변형(Permanent Deformation) 없이 이러한 상황을 견딜 수 있어야 한다. 따라서 기계적 내구성과 효율은 서로 독립적으로 경쟁하는 사양이 아니라 상호 보완적인 요구조건으로 평가해야 한다.

궁극적으로 감속비와 동력전달 효율은 모터 성능(Motor Capability)을 실제 휠 수준 이동 성능(Wheel-Level Mobility Performance)과 연결한다. 성공적인 동력전달계는 적절한 토크 증폭(Torque Multiplication), 충분한 차량 속도, 허용 가능한 에너지 손실(Energy Losses), 지속 및 과도 하중(Sustained and Transient Loading) 조건에서의 신뢰성 있는 운전을 제공해야 한다. 해석적 계산(Analytical Calculations), 효율 매핑(Efficiency Mapping), 시뮬레이션 및 현장 검증(Field Validation)을 결합하면 지형 대응 능력(Terrain Capability), 열적 내구성(Thermal Endurance), 에너지 효율(Energy Efficiency), 기계적 신뢰성(Mechanical Reliability) 사이의 균형을 확보하는 동력전달 구성을 선정할 수 있다.

## 04.07 Thermal Load and Continuous Duty Rating

![](images/image7.png){width="7.268055555555556in" height="7.268055555555556in"}

열 부하(Thermal Load)와 연속 운전 정격(Continuous Duty Rating)은 로봇 동력전달계(Robotic Drivetrain)가 요구되는 이동 성능(Mobility Performance)을 지속적으로 유지할 수 있는지를 결정하는 핵심 요소이다. 전기모터(Electric Motor), 인버터(Inverter), 감속기(Gearbox)는 운전 중 전기적 또는 기계적 에너지 손실(Energy Losses)이 발생할 때마다 열을 생성한다. 지형 대응 자율이동로봇(Terrain-Capable Autonomous Mobile Robot)에서는 장시간 등판(Prolonged Climbing), 저속 장애물 극복(Low-Speed Obstacle Negotiation), 고중량 적재물 운송(Heavy Payload Transportation), 반복적인 가속 주기(Repeated Acceleration Cycles) 중에 열 부하가 특히 중요해진다.

연속 운전 정격은 정의된 환경 및 냉각 조건(Environmental and Cooling Conditions)에서 지정된 온도 한계(Temperature Limits)를 초과하지 않고 구성요소가 지속적으로 견딜 수 있는 운전 부하(Operating Load)를 정의한다. 짧은 시간 동안만 사용할 수 있는 최대 토크(Peak Torque)와 달리 연속 토크(Continuous Torque)는 안정적인 열적 평형(Thermal Balance)에 의해 뒷받침되어야 한다. 높은 순간 토크(Instantaneous Torque)를 발생시킬 수 있는 모터라도 냉각 시스템(Cooling System)이 발생한 열을 충분히 방출하지 못한다면 지속적인 지형 주행(Sustained Terrain Operation)에 적합하지 않을 수 있다.

모터의 열 손실(Thermal Losses)은 여러 물리적 메커니즘(Physical Mechanisms)에서 발생한다. 동손(Copper Losses)은 전류가 고정자 권선(Stator Windings)을 통과할 때 발생하며, 일관되게 정의된 전류와 권선 저항(Winding Resistance)에 대해 P_copper = I²R로 근사할 수 있다. 철손(Iron Losses)은 변화하는 자기장(Magnetic Fields)으로 인해 발생하며, 기계적 마찰(Mechanical Friction)과 풍손(Windage)도 추가적인 발열에 기여한다. 인버터의 스위칭 손실(Switching Losses)과 도통 손실(Conduction Losses) 역시 전체 구동 시스템(Drive System)의 열적 부담을 증가시킨다.

동손은 토크 발생에 일반적으로 상당한 전류가 필요하기 때문에 저속 고토크 운전(Low-Speed High-Torque Operation)에서 특히 중요하다. 회전속도가 낮으면 권선 손실(Winding Losses)이 상당하더라도 기계적 출력(Mechanical Output Power)은 상대적으로 작을 수 있다. 이러한 특성은 장애물 등판(Obstacle Climbing)이나 이동 불능 복구(Immobilization Recovery) 과정에서 까다로운 운전 조건을 형성한다. 따라서 최대 출력 정격(Maximum Power Rating)만을 기준으로 선정한 동력전달계는 저속 지형 이동성(Slow Terrain Mobility)에 필요한 열적 요구조건(Thermal Requirements)을 과소평가할 수 있다.

모터의 열적 거동(Thermal Behavior)은 집중 열저항 및 열용량 모델(Lumped Thermal Resistance and Capacitance Model)을 사용하여 근사할 수 있다. 단순화된 표현에서 온도 상승(Temperature Rise)은 발생 열량(Generated Heat), 주변 환경으로의 열저항(Thermal Resistance), 저장된 열에너지(Stored Thermal Energy)에 따라 결정된다. 이를 나타내는 지배 방정식(Governing Equation)은 C_th × dT/dt = P_loss − (T − T_ambient)/R_th로 표현할 수 있다. 이 모델은 동력전달계 부하가 변화하는 조건에서 온도 변화(Temperature Evolution)를 초기 추정하는 방법을 제공한다.

열저항(Thermal Resistance)은 일정한 발열률(Heat Generation Rate)에 의해 발생하는 정상상태 온도 상승(Steady-State Temperature Rise)을 결정한다. 일정한 조건에서 근사적인 평형 관계(Equilibrium Relationship)는 ΔT = P_loss × R_th로 표현된다. 열용량(Thermal Capacitance)은 온도가 해당 평형 상태에 접근하는 속도를 결정한다. 열질량(Thermal Mass)이 큰 구성요소는 즉각적인 과열 없이 짧은 과부하(Brief Overloads)를 견딜 수 있지만, 냉각 간격(Cooling Intervals)이 충분하지 않은 반복 운전에서는 온도가 계속 상승할 수 있다.

연속 토크 능력(Continuous Torque Capability)은 허용 권선 온도(Permissible Winding Temperature) 및 냉각 효과(Cooling Effectiveness)와 밀접하게 관련된다. 동손은 전류의 제곱에 대략 비례하여 증가하므로 토크 요구량이 조금만 증가하더라도 열 부하는 불균형적으로 크게 증가할 수 있다. 정확한 관계는 모터 특성(Motor Characteristics)과 제어 전략(Control Strategy)에 따라 달라진다. 따라서 연속 토크 정격(Continuous Torque Ratings)은 허용 운전시간이 토크에 선형적으로 비례한다고 가정하지 않고 제조사의 열적 사양(Manufacturer Thermal Specifications)을 기준으로 해석해야 한다.

모터 온도(Motor Temperature)는 조립체(Assembly) 전체에서 반드시 균일하지는 않다. 고정자 권선(Stator Windings), 회전자 자석(Rotor Magnets), 베어링(Bearings), 하우징 표면(Housing Surfaces), 내장 온도 센서(Embedded Temperature Sensors)는 서로 다른 온도와 응답시간(Response Times)을 나타낼 수 있다. 하우징 온도 측정값(Housing Temperature Measurement)이 적정 수준을 유지하더라도 내부 권선은 허용 한계에 접근할 수 있다. 신뢰성 있는 열 보호(Thermal Protection)를 위해서는 센서 설치 위치(Sensor Placement), 내부 온도 구배(Internal Thermal Gradients), 간접 온도 추정(Indirect Temperature Estimation)의 한계를 이해해야 한다.

인버터 열 부하(Inverter Thermal Loading)는 모터 발열(Motor Heating)과 함께 평가해야 한다. 반도체 도통 손실(Semiconductor Conduction Losses)은 전류와 소자 특성(Device Characteristics)에 따라 달라지며, 스위칭 손실은 전압, 전류, 스위칭 주파수(Switching Frequency), 제어 전략에 영향을 받는다. 인버터 내부에서 발생한 열은 열전달 접합부(Thermal Interfaces)와 냉각 구조(Cooling Structures)를 통해 방출되어야 한다. 모터가 온도 한계 내에 있더라도 인버터가 보호 임계값(Protection Threshold)에 도달하여 가용 구동 전류(Available Drive Current)를 감소시킬 수 있다.

감속기는 기어(Gears), 베어링, 씰(Seals), 윤활유(Lubricant) 내부에서 기계적 손실이 열로 변환되므로 추가적인 열적 제약(Thermal Constraints)을 발생시킨다. 높은 토크는 접촉 하중(Contact Loading)을 증가시키며, 회전속도는 마찰과 윤활유 교반(Lubricant Agitation)에 영향을 미친다. 감속기 온도(Gearbox Temperature)는 윤활유 점도(Lubricant Viscosity), 마모 거동(Wear Behavior), 구성요소 내구성(Component Durability)에 영향을 준다. 따라서 연속 동력전달계 성능(Continuous Drivetrain Performance)은 모터 온도만을 유일한 제약조건으로 취급하지 않고 모터, 인버터 및 동력전달 장치(Transmission)의 열적 한계를 동시에 충족해야 한다.

냉각 성능(Cooling Performance)은 설치 조건(Installation Conditions)에 크게 의존한다. 개방된 공기 환경(Open-Air Environment)에서의 모터 시험은 밀폐된 로봇 외함(Sealed Robot Enclosure) 내부에서 운전하는 경우보다 효과적인 대류(Convection)를 제공할 수 있다. 방진(Dust Protection), 방수(Waterproofing), 소형 패키징(Compact Packaging), 인접한 발열 전자장치(Heat-Generating Electronics)는 공기 흐름(Airflow)을 제한하고 내부 온도를 증가시킬 수 있다. 열 설계(Thermal Design)에는 실제 차체 구성(Chassis Configuration), 장착 접합부(Mounting Interfaces), 주변 온도(Ambient Temperature), 예상 환경 노출(Environmental Exposure)을 반영해야 한다.

수동 냉각(Passive Cooling)은 전도(Conduction), 자연 대류(Natural Convection), 복사(Radiation)를 이용하여 동력전달계 구성요소에서 열을 방출한다. 방열판(Heat Sinks), 열전도성 장착판(Conductive Mounting Plates), 차체 구조물(Chassis Structures)은 추가적인 전력 소비 없이 방열 성능(Thermal Dissipation)을 향상시킬 수 있다. 능동 냉각(Active Cooling)은 팬(Fans), 펌프(Pumps), 액체 순환(Liquid Circulation)을 사용하여 열 제거 능력(Heat Removal Capability)을 증가시킨다. 그러나 능동 시스템은 전력 소비, 유지보수 요구조건(Maintenance Requirements), 고장 모드(Failure Modes), 환경 밀봉(Environmental Sealing) 문제를 추가하므로 함께 고려해야 한다.

지형 조건(Terrain Conditions)은 동력전달계의 열적 듀티 사이클(Thermal Duty Cycles)에 큰 영향을 미친다. 평탄한 바닥에서의 순항(Smooth-Floor Cruising)은 비교적 작은 연속 토크를 요구할 수 있지만, 연약 토양(Loose Soil), 급경사면(Steep Slopes), 거친 장애물(Rough Obstacles)은 지속적이거나 반복적인 고부하를 발생시킨다. 휠 슬립(Wheel Slip)은 차량 운동(Vehicle Movement)을 비례적으로 증가시키지 않으면서 모터 전류를 증가시킬 수 있다. 따라서 열 부하 예측(Thermal Load Prediction)에서는 이동 거리(Distance Traveled)나 평균 차량 속도(Average Vehicle Speed)가 모터 발열을 충분히 나타낸다고 가정하지 않고 지형 의존 토크 및 속도 이력(Terrain-Dependent Torque and Speed Histories)을 사용해야 한다.

대표적인 듀티 사이클(Representative Duty Cycle)은 임무(Mission) 전체에서 토크, 회전속도(Rotational Speed), 운전 지속시간(Operating Duration)이 어떻게 변화하는지를 설명한다. 여기에는 가속(Acceleration), 순항(Cruising), 등판(Climbing), 선회(Turning), 정지(Stopping), 복구 동작(Recovery Events)이 포함될 수 있다. 각 운전 조건은 서로 다른 전기적 및 기계적 손실(Electrical and Mechanical Losses)을 발생시킨다. 열적 평가(Thermal Evaluation)에서는 구성요소의 열용량과 냉각 거동(Cooling Behavior)을 고려하면서 이러한 손실을 시간에 따라 적분해야 한다. 평균 토크(Average Torque)만으로는 일반적으로 발열을 정확하게 특성화하기 어렵다.

반복적인 최대 토크 상황(Repeated Peak Torque Events)은 각각의 상황이 제조사의 단시간 정격(Short-Duration Rating) 내에 있더라도 누적 온도 상승(Cumulative Temperature Increase)을 발생시킬 수 있다. 열적 회복(Thermal Recovery)은 운전 상황 사이의 시간, 주변 환경 조건(Ambient Conditions), 열전달 능력(Heat Transfer Capability)에 따라 달라진다. 따라서 연속적인 장애물 등판(Obstacle Climbs)은 중간 부하에서 수행하는 단일 장시간 등판보다 더 까다로운 조건이 될 수 있다. 최대 토크 지속시간 한계(Peak Torque Duration Limits)는 현실적인 운전 발생 빈도(Event Frequency)와 초기 구성요소 온도(Initial Component Temperature)를 기준으로 평가해야 한다.

열적 정격 저감(Thermal Derating)은 구성요소 온도가 지정된 한계에 접근함에 따라 가용 토크(Available Torque) 또는 전류를 감소시키는 보호 제어 메커니즘(Protective Control Mechanism)이다. 정격 저감은 권선(Windings), 전력 반도체(Power Semiconductors), 자석(Magnets), 윤활되는 기계 구성요소(Lubricated Mechanical Components)의 손상을 방지할 수 있다. 그러나 토크 감소는 경사면 등판(Slope Climbing)이나 장애물 복구(Obstacle Recovery) 능력을 저하시킬 수 있다. 따라서 이동성 설계(Mobility Design)에서는 특히 안전 필수 기동(Safety-Critical Maneuvers) 중 현실적인 열적 정격 저감 이후에도 로봇이 필수 성능(Essential Performance)을 유지할 수 있는지 평가해야 한다.

배터리 및 전원 공급 조건(Battery and Electrical Supply Conditions)도 동력전달계 발열에 영향을 미친다. 배터리 전압(Battery Voltage)이 낮아지면 모터 회전속도와 제어 제약(Control Constraints)에 따라 유사한 전력을 유지하기 위해 더 높은 전류가 필요할 수 있다. 케이블 저항(Cable Resistance), 커넥터 손실(Connector Losses), 인버터 운전 효율(Inverter Operating Efficiency)은 추가적인 발열에 기여한다. 배전 구성요소(Electrical Distribution Components)는 지속 전류(Sustained Current)와 예상 주변 온도에 적합한 정격을 가져야 한다. 열 분석(Thermal Analysis)에서는 모터 조립체(Motor Assembly)뿐 아니라 전체 전력 공급 경로(Power Delivery Path)를 고려해야 한다.

다륜 로봇 플랫폼(Multiwheel Robotic Platforms)에서는 구동 장치(Drive Units) 사이에 불균등한 열 부하(Unequal Thermal Loading)가 발생할 수 있다. 선회, 불균일 지형 통과(Uneven Terrain Traversal), 일부 휠의 하중 감소(Partial Wheel Unloading) 중에는 특정 모터가 다른 모터보다 높은 토크 또는 회전속도로 운전될 수 있다. 냉각 조건과 구성요소 효율(Component Efficiencies)이 다를 수 있으므로 동일한 토크 명령(Equal Torque Commands)이 반드시 동일한 온도를 발생시키는 것은 아니다. 개별 온도 모니터링(Individual Temperature Monitoring)과 열 인식 토크 배분(Thermal-Aware Torque Allocation)은 국부 과열(Localized Overheating)을 줄이고 전체 동력전달계 가용성(Drivetrain Availability)을 향상시킬 수 있다.

열 시뮬레이션(Thermal Simulation)은 모터 손실 맵(Motor Loss Maps), 감속기 효율 모델(Gearbox Efficiency Models), 인버터 특성(Inverter Characteristics), 환경 열전달 가정(Environmental Heat Transfer Assumptions)을 결합할 수 있다. 차량 동역학 시뮬레이션(Vehicle Dynamics Simulation)은 이러한 열 모델(Thermal Models)의 입력으로 사용되는 토크-속도 궤적(Torque-Speed Trajectories)을 제공한다. 매개변수 연구(Parameter Studies)를 통해 적재하중(Payload), 경사면 운전시간(Slope Duration), 지형 저항(Terrain Resistance), 주변 온도, 냉각 성능을 검토할 수 있다. 모델 예측(Model Predictions)은 구성요소의 최대 온도(Maximum Component Temperatures)와 열적 한계에 도달하는 데 필요한 시간을 모두 식별해야 한다.

실험적 검증(Experimental Validation)에서는 대표적인 연속 및 간헐 듀티 사이클(Continuous and Intermittent Duty Cycles)을 재현하면서 모터 전류, 전압, 회전속도, 토크 및 구성요소 온도를 기록해야 한다. 시험에는 적용 가능한 경우 지속적인 등판(Sustained Climbing), 반복적인 장애물 극복(Repeated Obstacle Negotiation), 고중량 적재 운전(Heavy Payload Operation), 높은 주변 온도 조건(High Ambient Temperature Conditions)을 포함해야 한다. 온도 측정(Temperature Measurements)은 지연된 열적 응답(Delayed Thermal Responses)을 포착할 수 있을 만큼 충분히 오래 지속해야 한다. 시뮬레이션 결과와 비교하면 열적 매개변수(Thermal Parameters)를 개선하고 설치 조건에 따른 냉각 한계(Installation-Dependent Cooling Limitations)를 식별하는 데 도움이 된다.

연속 운전 합격 기준(Continuous Duty Acceptance Criteria)에는 허용 온도(Permissible Temperatures), 지속 토크(Sustained Torque), 운전 지속시간, 주변 환경 조건, 허용 성능 저하(Allowable Performance Reduction)를 명시해야 한다. 성공적인 시험은 즉각적인 정지(Immediate Shutdown) 없이 작동하는 것 이상을 입증해야 한다. 동력전달계는 허용 가능한 구성요소 온도와 신뢰성 여유도(Reliability Margins)를 유지하면서 충분한 토크 및 속도 능력(Torque and Speed Capability)을 확보해야 한다. 시험 증거(Test Evidence)에는 냉각 구성(Cooling Configuration), 적재하중, 지형 조건, 고부하 상황의 발생 빈도(High-Load Event Frequency)도 기록해야 한다.

궁극적으로 열 부하 공학(Thermal Load Engineering)은 동력전달계 성능(Drivetrain Performance)을 장기 신뢰성(Long-Term Reliability) 및 임무 지속 능력(Mission Endurance)과 연결한다. 높은 최대 토크는 시스템이 허용할 수 없는 성능 저하(Performance Degradation) 없이 관련 열을 관리할 수 있을 때에만 가치가 있다. 손실 추정(Loss Estimation), 열 모델링(Thermal Modeling), 현실적인 듀티 사이클, 보호 제어(Protective Control), 실험적 검증을 결합하면 까다로운 지형 조건 전반에서 신뢰성 있는 이동성(Dependable Mobility)을 지원하는 연속 운전 한계(Continuous Operating Limits)를 확립할 수 있다.

## 04.08 Multiwheel Drive Torque Allocation

![](images/image8.png){width="7.268055555555556in" height="7.268055555555556in"}

다륜 구동 토크 배분(Multiwheel Drive Torque Allocation)은 신뢰성 있는 차량 이동성(Vehicle Mobility)을 확보하기 위해 독립적으로 구동되는 휠(Independently Driven Wheels) 사이에 추진 토크(Propulsion Torque)와 제동 토크(Braking Torque)를 어떻게 분배할 것인지를 결정한다. 4륜, 6륜 및 8륜 로봇 플랫폼(Four-Wheel, Six-Wheel, and Eight-Wheel Robotic Platforms)은 가속, 선회, 경사면 주행 및 장애물 극복 과정에서 불균등한 휠 하중(Unequal Wheel Loading)을 경험한다. 효과적인 토크 배분은 동일한 토크 명령(Identical Torque Commands)이 동일한 구동 성능을 생성한다고 가정하지 않고 가용 접지력(Traction Availability), 모터 성능(Motor Capability), 차량 안정성(Vehicle Stability), 에너지 효율(Energy Efficiency)을 고려해야 한다.

토크 배분의 기본 목표(Fundamental Objective)는 개별 휠의 제약조건(Individual Wheel Constraints)을 준수하면서 요구되는 전체 종방향 구동력(Total Longitudinal Driving Force)을 생성하는 것이다. 유효 구름 반경(Effective Rolling Radius)이 r_i인 휠의 경우 이상적인 조건에서 구동력은 F_i = T_i / r_i로 근사할 수 있다. 실제 전달 구동력(Transmitted Driving Force)은 타이어-지면 상호작용(Tire-Ground Interaction)과 구름 저항(Rolling Resistance)에 의해 제한된다. 따라서 휠이 접지력 한계(Traction Limit)에 접근하면 명령 토크(Commanded Torque)를 증가시키더라도 유효 추진력(Useful Propulsion)이 반드시 증가하는 것은 아니다.

수직 휠 하중(Normal Wheel Load)은 가용 접지력(Available Traction)을 결정하는 주요 요소이다. 단순화된 마찰 모델(Simplified Friction Model)에서 최대 종방향 힘(Maximum Longitudinal Force)은 F_max,i = μ_i × N_i로 근사할 수 있으며, 여기서 μ_i는 유효 마찰계수(Effective Friction Coefficient), N_i는 수직 하중(Normal Load)을 의미한다. 변형 가능한 지형(Deformable Terrain)에서는 접지력이 침하(Sinkage), 슬립(Slip), 토양 전단 거동(Soil Shear Behavior)에 의해서도 영향을 받는다. 따라서 토크 배분은 일정한 마찰계수(Constant Friction Coefficient)에만 의존하지 않고 지형 의존 접지력 추정(Terrain-Dependent Traction Estimates)을 활용해야 한다.

불균등한 휠 하중(Unequal Wheel Loads)은 차량 형상(Vehicle Geometry), 적재하중 분포(Payload Distribution), 서스펜션 관절 운동(Suspension Articulation), 지형 불규칙성(Terrain Irregularities)으로 인해 발생한다. 장애물 등판(Obstacle Climbing) 중에는 특정 휠이 일시적으로 차량 중량의 상당 부분을 지지하는 반면, 다른 휠은 하중이 감소하거나 지면 접촉(Ground Contact)을 상실할 수 있다. 동일 토크 배분(Equal Torque Distribution)은 하중이 감소한 휠의 공회전(Wheel Spin)을 유발하면서 하중이 큰 휠의 구동 능력을 충분히 활용하지 못하게 할 수 있다. 하중 인식 토크 배분(Load-Aware Torque Allocation)은 효과적인 지면 구동력(Effective Ground Force)을 생성할 수 있는 휠로 사용 가능한 토크를 재분배한다.

휠 슬립(Wheel Slip)은 접지력 활용도(Traction Utilization)를 나타내는 중요한 지표이다. 과도한 양의 슬립(Excessive Positive Slip)은 구동 휠의 회전이 증가하지만 차량 운동(Vehicle Motion)은 그에 비례하여 증가하지 않을 때 발생한다. 슬립 추정(Slip Estimation)은 휠 엔코더(Wheel Encoders), 관성 측정(Inertial Measurements), 차량 속도 추정(Vehicle Velocity Estimates)을 결합하여 수행할 수 있다. 접지력 제어기(Traction Controller)는 슬립이 발생하는 휠의 토크를 감소시키면서 접촉 상태가 양호한 휠로 요구 토크를 재분배할 수 있다. 그러나 연약 토양(Loose Soil)에서는 최대 접지력(Maximum Traction)을 확보하기 위해 일정 수준의 슬립이 필요할 수 있다.

다륜 차량(Multiwheel Vehicle)에서 전체 요구 구동 토크(Total Requested Drive Torque)는 비교 가능한 휠 축(Wheel Shafts)에서 토크를 표현하는 경우 T_total = ΣT_i로 나타낼 수 있다. 그러나 휠 반경(Wheel Radii), 접촉 조건(Contact Conditions), 동력전달계 효율(Drivetrain Efficiencies)이 서로 다를 수 있으므로 이러한 합산만으로 올바른 토크 배분을 결정할 수는 없다. 실용적인 제어기(Practical Controller)는 개별 휠 토크 명령(Individual Wheel Torque Commands)으로 변환하기 전에 요구 차량 구동력(Required Vehicle Force)과 요 모멘트(Yaw Moment)를 먼저 정의해야 한다.

선회(Turning)는 좌우 휠의 구동력이 차량의 요 운동(Yaw Motion)에 서로 다르게 기여하므로 추가적인 요구조건을 발생시킨다. 스키드 스티어 플랫폼(Skid-Steer Platform)에서는 좌우 휠의 차등 토크(Differential Wheel Torque)가 선회 모멘트(Turning Moment)를 생성할 수 있지만, 타이어의 횡방향 마찰 저항(Lateral Tire Scrubbing)은 상당한 저항을 발생시킨다. 요구 토크 분포(Required Torque Distribution)는 선회 반경(Turning Radius), 지형 마찰(Terrain Friction), 차량 형상 및 휠 하중에 따라 달라진다. 과도한 차등 토크(Aggressive Differential Torque)는 기동성(Maneuverability)을 향상시키지 못하면서 에너지 소비, 타이어 마모(Tire Wear), 구조 하중(Structural Loading)을 증가시킬 수 있다.

6륜 구성(Six-Wheel Configuration)은 전륜(Front Wheels), 중륜(Middle Wheels), 후륜(Rear Wheels)이 서로 다른 접촉 조건을 경험할 수 있으므로 추가적인 복잡성을 발생시킨다. 서스펜션 형상(Suspension Geometry)은 장애물 통과(Obstacle Traversal) 중 수직 하중이 어떻게 분배되는지를 결정한다. 수직 하중이 작은 중륜은 상당한 토크가 명령되더라도 유효 접지력(Useful Traction)을 거의 제공하지 못할 수 있다. 따라서 토크 배분은 각 차축(Axle)에 고정된 비율을 할당하기보다 측정되거나 추정된 접촉력(Contact Forces)에 대응해야 한다.

모터 및 감속기의 한계(Motor and Gearbox Limitations)는 각 휠에서 사용할 수 있는 토크를 제한한다. 최대 전류(Maximum Current), 연속 토크 정격(Continuous Torque Ratings), 회전속도(Rotational Speed), 동력전달 효율(Transmission Efficiency)은 실행 가능한 구동 명령(Feasible Drive Commands)을 결정한다. 열적 정격 저감(Thermal Derating)은 장시간 운전 중 개별 구동 장치(Drive Units)의 성능을 감소시킬 수 있다. 효과적인 토크 배분 시스템은 이러한 변화하는 한계를 고려해야 하며, 이미 운전 한계(Operating Boundary)에 접근한 다른 모터에 과도한 요구 토크가 전달되지 않도록 해야 한다.

에너지 효율적인 토크 배분(Energy-Efficient Torque Allocation)은 서로 다른 휠 토크 및 회전속도 조합에서 발생하는 손실을 고려한다. 모터 효율 맵(Motor Efficiency Maps), 감속기 손실(Gearbox Losses), 타이어 슬립 특성(Tire Slip Characteristics)을 활용하면 에너지 소비가 낮은 운전점(Operating Points)을 식별할 수 있다. 휠 하중이나 모터 효율이 서로 다른 경우 동일 토크 배분이 항상 최적은 아니다. 그러나 적은 수의 휠에 토크를 집중시키면 전류 관련 손실(Current-Related Losses)이 증가할 수 있으므로 균형 잡힌 최적화(Balanced Optimization)가 필요하다.

토크 배분은 제약조건이 있는 최적화 문제(Constrained Optimization Problem)로 정식화할 수 있다. 제어기는 요구 종방향 힘(Requested Longitudinal Force)과 요 모멘트를 충족하면서 슬립, 전기적 손실(Electrical Losses), 열 부하(Thermal Loading)를 최소화하는 휠 토크 명령을 탐색한다. 제약조건에는 모터 토크 한계(Motor Torque Limits), 접지력 경계(Traction Boundaries), 휠 속도(Wheel Speed), 허용 차량 운동(Allowable Vehicle Motion)이 포함된다. 가중치(Weighting Factors)는 서로 다른 운전 조건에서 이동성(Mobility), 효율(Efficiency), 구성요소 보호(Component Protection)의 상대적인 중요도를 결정한다.

실시간 구현(Real-Time Implementation)을 위해서는 휠 하중, 접지 상태(Traction State), 동력전달계 성능(Drivetrain Capability)에 대한 신뢰성 있는 추정이 필요하다. 직접 하중 센서(Direct Load Sensors)는 유용한 측정값을 제공하지만 하드웨어 복잡성(Hardware Complexity)을 증가시킨다. 모델 기반 추정기(Model-Based Estimators)는 서스펜션 변위(Suspension Displacement), 관성 가속도(Inertial Acceleration), 차량 동역학(Vehicle Dynamics)으로부터 하중 이동(Load Transfer)을 추론할 수 있다. 지형 상호작용(Terrain Interaction)에는 불확실성이 존재하므로 토크 배분 알고리즘(Allocation Algorithms)은 추정 오차(Estimation Errors)를 허용하고 차량을 불안정하게 만들 수 있는 급격한 토크 변화(Abrupt Torque Changes)를 방지해야 한다.

급경사면 등판(Steep Slope Climbing) 중에는 토크 배분이 과도한 슬립과 바람직하지 않은 하중 이동(Undesirable Load Transfer)을 방지하면서 충분한 전체 추진력(Total Propulsion)을 유지해야 한다. 수직 하중이 큰 휠은 해당 모터가 허용 한계(Allowable Limits) 내에서 운전되는 경우 더 높은 토크를 수용할 수 있다. 제어된 내리막 주행(Controlled Descent)에서는 음의 토크 배분(Negative Torque Allocation)이 회생 제동 능력(Regenerative Braking Capacity)과 접지력도 고려해야 한다. 안정적인 제동(Stable Braking)을 위해서는 제어되지 않는 미끄러짐(Uncontrolled Sliding)이나 과도한 요 운동(Excessive Yaw Motion)을 방지하도록 휠 사이의 협조 제어(Coordinated Control)가 필요하다.

장애물 극복(Obstacle Negotiation)은 휠 접촉 상태(Wheel Contact)와 요구 토크(Required Torque)의 급격한 변화를 발생시킨다. 선행 휠(Leading Wheel)이 단차(Step)에 접촉하면 다른 휠이 계속 추진력을 제공하는 동안 해당 휠의 토크 요구량이 급격하게 증가할 수 있다. 차체(Chassis)가 장애물을 넘어 이동하면 하중 분포(Load Distribution)가 다시 변화한다. 적응형 토크 배분(Adaptive Torque Allocation)은 이러한 변화에 대응하여 연속적인 등판 성능(Climbing Continuity)을 향상시킬 수 있지만, 움직임이 제한된 휠(Blocked Wheel)에 과도한 토크를 가하면 동력전달계 구성요소(Drivetrain Components)가 손상되거나 차량 피치(Vehicle Pitch)가 증가할 수 있다.

고장 허용성(Fault Tolerance)은 독립적으로 제어되는 다륜 구동계(Independently Controlled Multiwheel Drives)의 또 다른 중요한 장점이다. 모터가 과열(Overheating)되거나 통신 장애(Communication Loss)가 발생하거나 사용할 수 없게 되면, 나머지 휠은 자신의 접지력 및 토크 한계(Traction and Torque Limits) 내에서 이를 보완할 수 있다. 제어기는 현재 지형 조건(Current Terrain Conditions)에서 성능이 감소한 상태의 이동(Reduced Mobility)이 여전히 안전한지를 판단해야 한다. 고장 복구(Fault Recovery)는 어떠한 상황에서도 정상 성능(Normal Performance)을 유지하려고 시도하기보다 차량 안정성(Vehicle Stability)과 제어된 정지(Controlled Stopping)를 우선해야 한다.

시뮬레이션(Simulation)은 토크 배분 전략(Torque Allocation Strategies)을 비교하기 위한 체계적인 환경을 제공한다. 다물체 차량 모델(Multibody Vehicle Models)은 서스펜션 관절 운동, 휠 하중, 타이어-지면 접촉(Tire-Ground Contact), 개별 모터 동역학(Individual Motor Dynamics)을 표현할 수 있다. 경사면, 암석(Rocks), 연약 토양, 비대칭 장애물(Asymmetric Obstacles)을 포함하는 시나리오는 동일 토크 배분(Equal Torque Allocation), 하중 비례 토크 배분(Load-Proportional Allocation), 접지력 인식 제어(Traction-Aware Control) 사이의 차이를 보여준다. 민감도 분석(Sensitivity Analysis)은 추정 오차나 구동기 지연(Actuator Delays)이 중요해지는 운전 조건을 식별하는 데 도움이 된다.

실험적 검증(Experimental Validation)에서는 개별 휠 토크(Individual Wheel Torque), 회전속도, 모터 전류(Motor Current), 온도(Temperature), 슬립률(Slip Ratio), 추정 수직 하중(Estimated Normal Load)을 기록해야 한다. 차량 수준 측정(Vehicle-Level Measurements)에는 종방향 속도(Longitudinal Velocity), 요 각속도(Yaw Rate), 가속도(Acceleration), 에너지 소비(Energy Consumption)가 포함되어야 한다. 시험에서는 반복 가능한 지형 조건(Repeatable Terrain Conditions)과 적재하중 구성(Payload Configurations)에서 토크 배분 방법을 비교해야 한다. 성능 평가(Performance Evaluation)에서는 성공적인 지형 통과(Successful Traversal), 과도한 슬립(Excessive Slip), 열 부하, 안정성 및 단위 이동 거리당 요구 에너지(Energy Required per Distance Traveled)를 고려해야 한다.

궁극적으로 다륜 구동 토크 배분은 지형 역학(Terrain Mechanics), 모터 성능(Motor Capability), 서스펜션 거동(Suspension Behavior), 차량 제어(Vehicle Control)를 연결한다. 그 목적은 단순히 토크를 수학적으로 분배하는 것이 아니라 사용 가능한 동력전달계 성능(Available Drivetrain Capability)을 유효하고 안정적인 지면 추진력(Useful and Stable Ground Propulsion)으로 변환하는 것이다. 접지력 추정(Traction Estimation), 하중 인식(Load Awareness), 구동기 제약조건(Actuator Constraints), 최적화(Optimization), 실험적 검증을 결합하면 동력전달계 구성요소를 보호하고 임무 효율(Mission Efficiency)을 유지하면서 변화하는 지형 전반에서 강건한 이동성(Robust Mobility)을 구현할 수 있다.
