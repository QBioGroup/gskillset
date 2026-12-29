# F03 参数容器：对称键 + 缺失聚合 + 1-4 独立

> **可迁移性：★★★ 任何"由类型标签查参数表"的程序**（力场、势函数、材料参数、实验数据库）
> **状态**：已提炼　**关联代码**：待接入

## 问题

力场参数查询有三个易错点，每个都真实出现过事故：

1. **对称性**：键参数 (i,j) 与 (j,i) 必须同一个；角参数 (i,j,k) 与 (k,j,i) 同；扭转有多重对称（正反序、端点交换）。手写查表常漏掉某一种顺序 → "某些分子能跑、某些不能"，极难查。
2. **缺失参数**：一个类型组合查不到时，若当场 `stop`，用户要改一次跑一次；若静默用 0，结果是错的但看不出来。
3. **1-4 特殊项**：同一对原子在 1-2/1-3/1-4 与非键场景用不同参数/缩放，混在一起就错。

## 模式

下面是参数查询的核心骨架。初始化时按已核实的类型总数分配 `values` 和 `defined`，将 `defined` 初始化为 `.false.`。写入和查询前检查类型下标。在进入能量计算前集中报告缺失项；`found=.false.` 时，返回的占位值不能视为物理参数。

```fortran
module mm_parameters
  use bmd_definitions, only : dp
  implicit none
  private
  public :: param_container_t, param_add2, param_get2, param_report_missing

  ! ---- 通用两体容器（键伸、1-4 LJ 等）----
  type :: param_container_t
     integer :: ntypes = 0
     real(dp), allocatable :: values(:,:)   ! (ntypes, ntypes) 稠密三角/对称
     logical,  allocatable :: defined(:,:)  ! 是否已赋值（区分"0 值"与"缺失"）
     character(len=32)     :: label = ''
     ! 缺失聚合
     integer :: n_missing = 0
     integer, allocatable :: missing_i(:), missing_j(:)
  end type

contains

  ! ---- 关键：对称键。永远 i<=j，调用方无需关心顺序 ----
  pure subroutine symmetric_key(i, j, ii, jj)
    integer, intent(in)  :: i, j
    integer, intent(out) :: ii, jj
    ii = min(i, j); jj = max(i, j)
  end subroutine

  subroutine param_add2(c, i, j, v)
    type(param_container_t), intent(inout) :: c
    integer, intent(in) :: i, j
    real(dp), intent(in) :: v
    integer :: ii, jj
    call symmetric_key(i, j, ii, jj)
    c%values(ii,jj) = v; c%values(jj,ii) = v   ! 双向填，读时无需再对称化
    c%defined(ii,jj) = .true.; c%defined(jj,ii) = .true.
  end subroutine

  ! ---- 查询：返回 found，不 stop；缺失登记聚合 ----
  subroutine param_get2(c, i, j, v, found)
    type(param_container_t), intent(inout) :: c   ! inout：要记缺失
    integer, intent(in) :: i, j
    real(dp), intent(out) :: v
    logical, intent(out) :: found
    integer :: ii, jj
    call symmetric_key(i, j, ii, jj)
    found = c%defined(ii,jj)
    if (found) then
       v = c%values(ii,jj)
    else
       v = 0.0_dp
       c%n_missing = c%n_missing + 1
       ! 记录（实际实现用可增长数组或去重集合）
    end if
  end subroutine

  ! ---- 运行一次后统一报告，而不是当场崩 ----
  subroutine param_report_missing(c, unit)
    type(param_container_t), intent(in) :: c
    integer, intent(in) :: unit
    if (c%n_missing > 0) then
       write(unit,'(a,a,a,i0,a)') ' [params] ', trim(c%label), &
            ' : ', c%n_missing, ' missing lookups (types listed below)'
       ! ... 列出唯一缺失组合 ...
    end if
  end subroutine
end module
```

**多体（角、扭转）键**：类型元组排序后映射为压缩表键。

```fortran
  ! 角 (i,j,k)：中心原子 j 特殊，两端可交换 → 键 = (min(i,k), j, max(i,k))
  ! 扭转 (i,j,k,l)：两种对称 → 键 = 字典序较小的那一个序列
  pure function dihedral_key(i,j,k,l) result(key)
    integer, intent(in) :: i,j,k,l
    integer :: key(4), rev(4)
    key = (/i,j,k,l/); rev = (/l,k,j,i/)
    if (lex_less(rev, key)) key = rev        ! 取字典序较小者
  end function
```

**1-4 独立容器**：同一物理量（如 LJ）建两个容器实例，`lj` 与 `lj14`，按"是否 1-4 对"选择容器。这比在单一容器里加 scale 字段更清晰（pDynamo 的做法）。

## 为什么是这个形状（取舍）

| 参考 | 做法 | 优点 | 代价 |
|---|---|---|---|
| pDynamo | `items` 字典 keyed by `MakeKey(label1,label2)`；`MakeMMTerms` 返回 `missingParameters` 集合 | 干净、可聚合报告 | Python 字典，Fortran 需自建 |
| tinker | `.prm` 文件按节组织 + 参数直接进各功能块数组 | 简单直接 | 对称性靠约定，缺失靠默认值 |
| 按元素硬编码 | 分支内直接返回参数 | 适合极小的试验 | 参数集变化时要改代码 |
| **本模式** | 对称键 + defined 掩码 + 缺失聚合 + 1-4 分容器 | 全覆盖、可审计 | 内存 O(ntypes²)（ntypes 通常 <200，可接受） |

## 陷阱

1. **用 0 表示缺失**：0 是合法参数值（如某些交叉项系数就是 0）。必须用独立 `defined` 逻辑数组，或用 NaN 哨兵（`ieee_value`）。
2. **只填一侧**：`values(i,j)=v` 忘记 `values(j,i)` → 某些遍历顺序读到 0。模式里双向填能杜绝。
3. **扭转顺序**。通常按目标势定义比较 (i,j,k,l) 和 (l,k,j,i)；中心轴或顺序改变可能有不同参数。尤其要为非正常扭转验证具体的排列规则。
4. **1-4 缩放与 1-4 参数是两件事**：LJ 有 ε/σ 的 1-4 专用值；静电有 1-4 缩放因子（0.8333 等）。前者进独立容器，后者进 connectivity 模块。
5. **类型编号从 0 还是 1 起**：Fortran 数组 1 起，但外部参数文件常 0 起（AMBER 类型码）。转换必须在读入层一次完成，内核只用 1 起。

## 验收测试

```fortran
! 测试1：初始化参数表后验证对称性
call param_add2(c, 3, 1, 0.5_dp)
call param_get2(c, 1, 3, v, ok); assert(ok .and. abs(v-0.5_dp)<1e-14)
call param_get2(c, 3, 1, v, ok); assert(ok .and. abs(v-0.5_dp)<1e-14)

! 测试2：缺失被登记且不崩
call param_get2(c, 2, 9, v, ok)
assert(.not. ok); assert(c%n_missing == 1)

! 测试3：0 值 ≠ 缺失
call param_add2(c, 1, 2, 0.0_dp)
call param_get2(c, 1, 2, v, ok); assert(ok)     ! 必须是 defined

! 测试4：扭转端点反转等价
call param_add4(c, 1,2,3,4, 1.2_dp)
call param_get4(c, 4,3,2,1, v, ok); assert(ok)  ! 反序可查
```

## 变体与边界

- **ntypes 很大（>2000，如材料数据库）**：稠密二维不可行，改哈希表或排序键 + 二分（`sorted_keys(:)`, `sorted_idx(:)`, `binary_search`）。
- **参数带多个分量**（ε、σ、q、极化率）：容器存 `real(dp) :: values(:,:,ncomp)`，或为每个分量建容器。前者更紧凑。
- **参数需要按环境变化**（如不同 pH 的质子化态）：容器加 `variant` 维度或建多个实例。
