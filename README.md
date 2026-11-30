
# Bài tập CTDL&GT – 211131

- Họ tên: [Đỗ Tiến Hoàng Vũ]
- MSV: 10125335
- Lớp: 10125N.1

| Buổi | Nội dung | Thư mục | Trạng thái |
|---|---|---|---|
| 01 | Đệ quy | Buoi01_DeQuy | Đã Nộp |
| 02 | Danh sách | Buoi02_DanhSach | Đã Nộp |
| 03 | Stack và Queue | Buoi03_Stack_Queue | Đã Nộp |
| 04 | Cây | Buoi04_Cay | Chưa nộp |
| 05 | Sắp xếp | Buoi05_SapXep | Chưa nộp |
| 06 | Tìm kiếm | Buoi06_TimKiem | Chưa nộp |
| BTL | Bài tập lớn | BaiTapLon | Chưa nộp |


BÀI TẬP MERGE SORT
1. Input / Output
- Input: Một mảng số nguyên chưa được sắp xếp.
- Output: Mảng được sắp xếp theo thứ tự tăng dần.

2. Giải thuật
sử dụng Merge Sort để sắp xếp mảng theo 3 bước:
- Chia mảng thành 2 phần nhỏ.
- Tiếp tục chia cho đến khi mỗi phần chỉ còn 1 phần tử.
- Ghép các phần tử lại theo thứ tự từ nhỏ đến lớn.
Độ phức tạp:
- Thời gian: (O(nlog n)).
- Bộ nhớ phụ: (O(n)).

3.Mã giả
MergeSort(mang):
    Nếu mảng chỉ có 1 phần tử:
        Dừng

    Chia mảng thành 2 phần

    MergeSort(nửa trái)
    MergeSort(nửa phải)

    Ghép 2 phần lại theo thứ tự tăng dần

4. Demo với mảng 5 phần tử
Mảng ban đầu: [5, 2, 3, 1, 4]

b1: chia mảng
[5, 2, 3]     [1, 4]

[5] [2, 3]    [1] [4]

[5] [2] [3]   [1] [4]

b2: ghép và sắp xếp
[2, 3]        [1, 4]

[2, 3, 5]     [1, 4]

b3: ghép lần cuối
[1, 2, 3, 4, 5]
 
kết quả:
[1, 2, 3, 4, 5]

5. Viết chương trình C#

using System;

class Solution
{
    public int[] SortArray(int[] nums)
    {
        MergeSort(nums, 0, nums.Length - 1);
        return nums;
    }

    static void MergeSort(int[] a, int left, int right)
    {
        if (left >= right)
            return;

        int mid = (left + right) / 2;

        MergeSort(a, left, mid);
        MergeSort(a, mid + 1, right);

        Merge(a, left, mid, right);
    }

    static void Merge(int[] a, int left, int mid, int right)
    {
        int[] temp = new int[right - left + 1];

        int i = left;
        int j = mid + 1;
        int k = 0;

        while (i <= mid && j <= right)
        {
            if (a[i] <= a[j])
                temp[k++] = a[i++];
            else
                temp[k++] = a[j++];
        }

        while (i <= mid)
            temp[k++] = a[i++];

        while (j <= right)
            temp[k++] = a[j++];

        for (int t = 0; t < k; t++)
            a[left + t] = temp[t];
    }
}

class Program
{
    static void Main()
    {
        int[] nums = { 5, 2, 3, 1, 4 };

        Solution s = new Solution();

        Console.WriteLine("Mang ban dau:");
        Console.WriteLine(string.Join(", ", nums));

        s.SortArray(nums);

        Console.WriteLine("Mang sau khi sap xep:");
        Console.WriteLine(string.Join(", ", nums));
    }
}
6. Kết luận
Qua bài tập này, em sử dụng thuật toán Merge Sort để sắp xếp một mảng số nguyên theo thứ tự tăng dần. Thuật toán hoạt động bằng cách chia mảng thành các phần nhỏ rồi ghép lại theo thứ tự.