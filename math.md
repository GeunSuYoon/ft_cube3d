# `math.md` — Ray-Casting 수학 원리 및 거리 보정

`ft_cube3d`에서 2D 격자 맵을 1인칭 3D 시점으로 투영하기 위해 사용하는 **벡터 연산, 회전 변환, DDA(Digital Differential Analyzer) 격자 탐색, 어안 렌즈 보정 수식**을 정리했습니다.

---

## 1. 좌표계와 카메라 모델

### 1.1. 2D 월드 좌표계
- 맵은 정수 격자 `(mapX, mapY)`로 구성되며, 각 셀의 크기는 `1 × 1` 단위입니다.
- 플레이어의 위치는 실수 좌표 벡터 $\vec{P} = (posX, posY)$로 표현합니다.

### 1.2. 방향 벡터와 카메라 평면
시야를 각도($\theta$) 대신 **방향 벡터 $\vec{D}$**와 **카메라 평면 벡터 $\vec{C}$**로 표현합니다. 두 벡터는 항상 서로 직교($\vec{D} \cdot \vec{C} = 0$)합니다.

| 기호 | 변수명 | 의미 | 초기 예시 (북쪽 `N` 기준) |
| --- | --- | --- | --- |
| $\vec{P}$ | `(posX, posY)` | 플레이어 월드 위치 | `(x + 0.5, y + 0.5)` |
| $\vec{D}$ | `(dirX, dirY)` | 시선 단위 방향 벡터 ($\|\vec{D}\| = 1$) | `(0, -1)` |
| $\vec{C}$ | `(planeX, planeY)` | 카메라 평면 반폭 벡터 | `(0.66, 0)` |

시야각(FOV)은 두 벡터의 길이 비율로 결정됩니다.

$$\text{FOV} = 2 \cdot \arctan\!\left(\frac{\|\vec{C}\|}{\|\vec{D}\|}\right)$$

$\|\vec{D}\| = 1$, $\|\vec{C}\| = 0.66$일 때 $\text{FOV} = 2 \cdot \arctan(0.66) \approx 66.85^\circ$가 됩니다.

---

## 2. 화면 열별 광선(Ray) 방향 계산

화면 너비가 $W$일 때, 각 수직 열 $x \in [0, W - 1]$를 카메라 평면 위의 정규화 좌표 `cameraX` $\in [-1, 1]$로 매핑합니다.

$$\text{cameraX} = \frac{2x}{W} - 1$$

- $x = 0$ (화면 왼쪽 끝): $\text{cameraX} = -1$
- $x = W / 2$ (화면 중앙): $\text{cameraX} = 0$
- $x = W - 1$ (화면 오른쪽 끝): $\text{cameraX} \approx +1$

해당 열로 쏘는 광선 방향 벡터 $\vec{R} = (rayDirX, rayDirY)$는 다음과 같습니다.

$$\vec{R} = \vec{D} + \text{cameraX} \cdot \vec{C}$$

$$rayDirX = dirX + planeX \cdot \text{cameraX}, \qquad rayDirY = dirY + planeY \cdot \text{cameraX}$$

> 각도(`cos`, `sin`)를 화면 열마다 호출하지 않고 벡터 선형 결합으로 광선을 생성하므로 계산이 빠르고, 이후 수직 투영 거리 계산과 자연스럽게 연결됩니다.

---

## 3. 플레이어 회전 및 이동 변환

### 3.1. 시점 회전 (2D 회전 행렬)
시점을 각도 $\theta$만큼 회전할 때는 방향 벡터 $\vec{D}$와 카메라 평면 $\vec{C}$에 동일한 2D 회전 행렬을 곱해 직교성과 FOV를 유지합니다.

$$\begin{bmatrix} x' \\ y' \end{bmatrix} = \begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix}$$

```c
old_dir_x = dir_x;
dir_x = dir_x * cos(rot) - dir_y * sin(rot);
dir_y = old_dir_x * sin(rot) + dir_y * cos(rot);

old_plane_x = plane_x;
plane_x = plane_x * cos(rot) - plane_y * sin(rot);
plane_y = old_plane_x * sin(rot) + plane_y * cos(rot);
```

### 3.2. 이동 및 스트레이프
이동 속도가 $v$일 때 각 입력에 따른 변위 벡터는 다음과 같습니다.

- **전진 (`W`) / 후진 (`S`)**: $\Delta\vec{P} = \pm v \cdot \vec{D}$
- **우측 이동 (`D`) / 좌측 이동 (`A`)**: $\vec{D}$를 $90^\circ$ 회전한 단위 직교 벡터 $\vec{D}_\perp = (-dirY, dirX)$ (또는 정규화된 카메라 평면 방향)을 사용해 $\Delta\vec{P} = \pm v \cdot \vec{D}_\perp$
- **슬라이딩 충돌 처리**: $X$축과 $Y$축 이동을 분리해 각각 벽 충돌 여부를 검사하면, 대각선으로 벽에 닿았을 때 멈추지 않고 벽면을 따라 부드럽게 미끄러집니다.

---

## 4. DDA(Digital Differential Analyzer) 격자 탐색

광선을 일정 간격($\Delta t$)으로 전진시키면 얇은 모서리를 건너뛰거나 연산량이 과도해집니다. DDA는 **광선이 정수 격자선($X$ 경계 또는 $Y$ 경계)과 만나는 지점만** 순차적으로 밟아 정확한 첫 벽면 충돌을 $O(\text{격자 거리})$에 찾습니다.

### 4.1. 단위 격자 이동 거리 (`deltaDist`)
광선이 $X$축 방향으로 1칸, 또는 $Y$축 방향으로 1칸 이동할 때 광선 방향으로 진행하는 거리입니다.

$$\text{deltaDistX} = \left|\frac{1}{rayDirX}\right|, \qquad \text{deltaDistY} = \left|\frac{1}{rayDirY}\right|$$

- $rayDirX = 0$ 또는 $rayDirY = 0$일 때 0으로 나누는 것을 방지하기 위해 매우 큰 상수(예: `1e30`)를 대입합니다.
- 엄밀히는 $\|\vec{R}\| / |rayDirX|$이지만, 이후 비율 비교와 수직 투영 거리 계산에서 $\|\vec{R}\|$이 소거되므로 위 단순화 식을 사용합니다.

### 4.2. 진행 방향(`step`)과 첫 격자선까지 거리(`sideDist`)
현재 플레이어가 속한 셀을 `(mapX, mapY) = (floor(posX), floor(posY))`라 할 때:

- **$rayDirX < 0$**: `stepX = -1`, `sideDistX = (posX - mapX) * deltaDistX`
- **$rayDirX \ge 0$**: `stepX = +1`, `sideDistX = (mapX + 1.0 - posX) * deltaDistX`
- **$rayDirY < 0$**: `stepY = -1`, `sideDistY = (posY - mapY) * deltaDistY`
- **$rayDirY \ge 0$**: `stepY = +1`, `sideDistY = (mapY + 1.0 - posY) * deltaDistY`

### 4.3. 격자 전진 반복 규칙
매 스텝마다 더 가까운 격자선 쪽으로 1칸 전진하며, 벽(`map[mapY][mapX] == '1'`)을 만나면 종료합니다.

- `sideDistX < sideDistY`이면:
  - `sideDistX += deltaDistX`, `mapX += stepX`, `side = 0` (세로 격자선, 동/서 벽 충돌)
- 그렇지 않으면:
  - `sideDistY += deltaDistY`, `mapY += stepY`, `side = 1` (가로 격자선, 남/북 벽 충돌)

---

## 5. 어안 렌즈(Fish-eye) 왜곡과 수직 투영 거리 보정

### 5.1. 왜곡이 발생하는 이유
플레이어 위치 $\vec{P}$에서 벽 충돌점까지의 **직선(유클리드) 거리** $d_{\text{euclid}}$를 그대로 벽 높이 계산에 쓰면, 평평한 벽을 정면으로 볼 때도 화면 가장자리 광선이 중앙 광선보다 길어져 벽이 볼록하게 휘어 보이는 **어안 렌즈 왜곡**이 발생합니다.

### 5.2. 수직 투영 거리 (`perpWallDist`)
카메라 평면에 평행한 직선 벽이 화면에서도 수평으로 일정한 높이를 유지하려면, 점 $\vec{P}$까지의 직선 거리가 아니라 **카메라 평면까지의 수직 거리**를 사용해야 합니다.

광선과 정면 시선 $\vec{D}$ 사이의 각도가 $\alpha$일 때:

$$d_{\perp} = d_{\text{euclid}} \cdot \cos\alpha$$

DDA에서 `deltaDist`를 $\|\vec{R}\|$로 나누지 않고 $|1 / rayDir|$로 정의했기 때문에, 충돌 직전의 누적 `sideDist` 값 자체가 이미 카메라 평면까지의 수직 투영 거리와 정확히 일치합니다.

- **세로 격자선 충돌 (`side == 0`)**:
  $$\text{perpWallDist} = \text{sideDistX} - \text{deltaDistX} = \frac{mapX - posX + \frac{1 - stepX}{2}}{rayDirX}$$
- **가로 격자선 충돌 (`side == 1`)**:
  $$\text{perpWallDist} = \text{sideDistY} - \text{deltaDistY} = \frac{mapY - posY + \frac{1 - stepY}{2}}{rayDirY}$$

> 삼각함수(`cos`)를 추가로 호출하지 않고 뺄셈 1회(`sideDist - deltaDist`)만으로 어안 렌즈 보정이 완료됩니다.

---

## 6. 관련 문서
- 수직 스트립 투영 및 텍스처 UV 매핑: [`draw_algorithm.md`](./draw_algorithm.md)
- 전체 파싱·루프·종료 흐름: [`flow.md`](./flow.md)
- [참고 문헌](https://lodev.org/cgtutor/raycasting.html)
