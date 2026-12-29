# F02 Fortran 坐标视图与所有权

典型坐标按 (3,n) 布局，每个原子的三个分量在内存中连续。仅当创建和同步副本确实构成瓶颈时，引入借用宿主的视图。连续原子区间使用列区间；乱序子集使用索引映射或显式打包。

下面的骨架以零基列偏移构建视图，访问方法接受一基局部列索引。无效范围返回空视图或空指针。调用方必须确保宿主具有 TARGET 属性，并且在所有视图及其派生指针使用期间保持存活且未重分配。

~~~fortran
module bmd_view
  use iso_fortran_env, only : dp => real64
  implicit none
  private
  public :: view3_t, make_view3, view3_col

  type :: view3_t
    private
    real(dp), pointer :: host(:,:) => null()
    integer :: offset = 0
    integer :: extent = 0
  end type view3_t

contains
  subroutine make_view3(host, offset, extent, view)
    real(dp), target, intent(inout) :: host(:,:)
    integer, intent(in) :: offset, extent
    type(view3_t), intent(out) :: view

    if (size(host, 1) /= 3) return
    if (offset < 0 .or. offset > size(host, 2) .or. extent < 0) return
    if (extent > size(host, 2) - offset) return

    view%host => host
    view%offset = offset
    view%extent = extent
  end subroutine make_view3

  function view3_col(view, index) result(column)
    type(view3_t), intent(in) :: view
    integer, intent(in) :: index
    real(dp), pointer :: column(:)

    nullify(column)
    if (.not. associated(view%host)) return
    if (index < 1 .or. index > view%extent) return
    column => view%host(:, view%offset + index)
  end function view3_col
end module bmd_view
~~~

视图释放时由宿主管理内存。这个访问函数返回可写借用；只读用途可以提供返回值语义的访问方法。MPI 通信缓冲区另外遵循连续性和在途操作的生命周期要求。

## 验收测试

- 建立偏移 2、长度 3 的视图，局部索引 1 对应宿主第 3 列。
- 通过返回的指针修改坐标，核对只有预期列发生变化。
- 测试空视图、越界访问、错误宿主形状和销毁视图后宿主仍可用。
