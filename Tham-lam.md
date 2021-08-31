# PHƯƠNG PHÁP THAM LAM VÀ BÀI TOÁN LẬP LỊCH GIẢM THIỂU TRỄ HẠN

## I. Giới thiệu giải thuật tham lam

Giải thuật tham lam (tiếng Anh: Greedy algorithm) là một thuật toán giải quyết một bài toán theo kiểu metaheuristic để tìm kiếm lựa chọn tối ưu địa phương ở mỗi bước đi với hy vọng tìm được tối ưu toàn cục.

Hiểu một cách đơn giản như sau :

``Bây giờ mẹ bạn cho bạn 2 tờ tiền mệnh giá 100.000 đ và 200.000 đ và bạn chỉ được chọn 1. Và đương nhiên mình sẽ chọn tờ 200.000 đ vì nó giá trị hơn mặc dù số lượng và kích thước của 2 tờ đều như nhau.``

**Thuật toán tham lam** là một cách tiếp cận để giải quyết vấn đề bằng cách chọn phương án tốt nhất hiện có mà không cần quan tâm về kết quả trong tương lai mà nó sẽ mang lại. Nói cách khác, nó sẽ lựa chọn tốt nhất một cách cục bộ nhằm mục đích tạo ra kết quả tốt nhất trên toàn cục.

Các thuật toán tham lam hoạt động hiệu quả cho các bài toán mà trong đó, ở mỗi bước đi, sẽ có một lựa chọn tối ưu cho bài toán đó, và sau bước cuối cùng, thuật toán đưa ra giải pháp tối ưu hoàn chỉnh cho bài toán.

Để thực hiện một thuật toán tham lam, ta sẽ xác định một cấu trúc con hoặc bài toán con tối ưu trong bài toán đó. Sau đó, xác định giải pháp sẽ bao gồm những gì (ví dụ: tổng lớn nhất, đường đi ngắn nhất, v.v.). Tạo một số cách lặp đi lặp lại để đi qua tất cả các bài toán con và xây dựng giải pháp.

Thuật toán tham lam được thực hiện như sau:

-   Ban đầu, tập giải pháp (chứa các câu trả lời) là rỗng.

-   Ở mỗi bước, một phần tử được thêm vào tập giải pháp.

-   Nếu tập giải pháp là khả thi, phần tử hiện tại được giữ lại.

-   Mặt khác, phần tử sẽ bị loại bỏ và không bao giờ được xem xét lại.

## II. Ưu điểm của thuật toán

-   Dễ dàng đưa ra phương án tốt nhất. Thông thường yêu cầu các phương án sắp xếp.
    
-   Thuật toán này có thể hoạt động tốt hơn các thuật toán khác (nhưng không phải trong mọi trường hợp).

## III. Nhược điểm

-   Khó thiết kế: Khi chúng ta đã tìm ra cách tiếp cận giải thuật tham lam phù hợp, việc thiết kế các thuật toán tham lam có thể dễ dàng. Tuy nhiên, việc tìm ra cách tiếp cận phù hợp có thể sẽ khó.
    
-   Khó xác định: Việc biểu diễn một thuật toán tham lam phù hợp thường đòi hỏi một lập luận sắc bén.

## IV. Các loại thuật toán tham lam

-   Lựa chọn và Thực thi: Đưa ra một tập hợp các thao tác, nhiệm vụ của là lập lịch cho các thao tác không trùng lặp tối đa hoặc loại bỏ số khoảng thời gian tối thiểu để có được khoảng thời gian tối đa không trùng lặp. Trong trường hợp mỗi khoảng thời gian hoặc thao tác đều mất một khoảng chi phí, chúng ta có thể cần phải chuyển sang quy hoạch động để giải quyết.
    
-   Frog Jumping: Thường là mảng. Kiểu thuật toán này thường đi với kiểu tọa độ của các bài toán quy hoạch động.
    
-   Nén dữ liệu.

-   Ghép đôi tệp.

-   Các thuật toán đồ thị, chẳng hạn như thuật toán cây khung tối thiểu (Prim và Kruskal), tìm đường đi nhỏ nhất (Dijkstra).

### 1. Bài toán tối ưu tổ hợp
Là một dạng của bài toán tối ưu, nó có dạng tổng quát như sau:
- Cho hàm f(X) = xác định trên một tập hữu hạn các phần tử D. Hàm f(X) đượcgọi là hàm mục tiêu.
- Mỗi phần tử X ∈ D có dạng X = (x1, x2... xn) được gọi là một phương án.
- Cần tìm một phương án X ∈ D sao cho hàm f(X) đạt min (max). Phương án X như thế được gọi là phương án tối ưu.
Ta có thể tìm thấy phương án tối ưu bằng phương pháp “vét cạn” nghĩa là xét tất cả các phương án trong tập D (hữu hạn) để xác đinh phương án tốt nhất. Mặc dù tập hợp D là hữu hạn nhưng để tìm phương án tối ưu cho một bài toán kích thước n bằng phương pháp “vét cạn” ta có thể cần một thời gian mũ.

### 2. Mô tả tổng quát của thuật toán
Khác với quy hoạch động, thường giải quyết các bài toán con từ dưới lên, một chiến lược (thuật toán) tham lam thường tiến triển theo cách từ trên xuống, phương án X được xây dựng bằng cách lựa chọn từng thành phần x<sub>i</sub> của X cho đến khi hoàn chỉnh (đủ n thành phần). Với mỗi x­<sub>i</sub> ta sẽ chọn x<sub>i</sub> tối ưu. Với cách này thì có thể ở bước cuối cùng ta không còn gì để chọn mà phải chấp nhận một giá trị cuối cùng còn lại.

### 3. Mô tả thuật toán
```cpp
void Greedy_Method(A, X) {
        //Xây dựng phương án X từ tập các đối tượng A
        // X = ∅;
    while (A != ∅) {
        x = select(A); // Hàm chọn x tốt nhất trong A
        A = A - x;
        if (Can_Accept(Best_Answer ∪ x) Best_Answer = (Best_Answer ∪ x);
        return Best_Answer; //Phương án tối ưu
    }
}
```
Ta có thể dễ dàng thấy tại sao các thuật toán như thế được gọi là “tham lam”. Tại mỗi bước, nó chọn “miếng ngon nhất” (được xác định bởi hàm chọn), nếu thấy có thể đưa vào nghiệm nó sẽ chọn ngay, nếu không nó sẽ bỏ đi, sau này không bao giờ xem xét lại. 
Cần lưu ý: Thuật toán tham lam trong một số bài toán, nếu xây dựng được hàm chọn thích hợp có thể cho nghiệm tối ưu. Trong nhiều bài toán, thuật toán tham lam chỉ tìm được nghiệm gần đúng vói nghiệm tối ưu.

### 4. Bài toán lập lịch giảm thiểu trễ hạn

#### Bài toán 

Có n công việc đánh số từ 1 đến n và một máy để thực hiện chúng. *Biết:*

- p<sub>i</sub> là thời gian cần thiết để hoàn thành công việc i.
- d<sub>i</sub> là thời hạn hoàn thành công việc i.

Máy bắt đầu hoạt động từ thời điểm 0. Mỗi công việc cần được thực hiện liên tục từ lúc bắt đầu cho tới khi kết thúc, không cho phép ngắt quãng. Khoảng thời gian thực hiện hai công việc bất kỳ chỉ được có nhiều nhất 1 điểm chung. Giả sử c<sub>i</sub> là thời điểm hoàn thành công việc i. Khi đó, nếu c<sub>i</sub>­ \> d<sub>i</sub> ta nói công việc i bị hoàn thành trễ hạn, còn nếu c<sub>i</sub> ≤ d<sub>i</sub> thì ta nói công việc i được hoàn thành đúng hạn.

#### Yêu cầu

Tìm trình tự thực hiện các công việc sao cho số công việc được hoàn thành trễ hạn là ít nhất (hay số công việc hoàn thành đúng hạn là nhiều nhất).

**Dữ liệu:** Vào từ file văn bản LICH.INP:

- Dòng đầu tiên chứa số nguyên dương n (0 \< n ≤ 100)
- - Dòng thứ 2 chứa n số nguyên dương p<sub>1</sub>, p<sub>2</sub>,…p<sub>n</sub> là thời gian thực hiện các công việc.
- Dòng thứ 3 chứa n số nguyên dương d<sub>1</sub>, d<sub>2</sub>, …d<sub>n</sub> là thời gian hoàn thành các công việc.

**Kết quả**

Ghi ra file văn bản LICH.OUT.

- Dòng đầu tiên ghi số lượng công việc được hoàn thành đúng hạn theo trình tự thu được.
- Dòng tiếp theo ghi trình tự thực hiện các công việc đã cho.

**Ví dụ**

<table>
<colgroup>
<col style="width: 45%" />
<col style="width: 54%" />
</colgroup>
<thead>
<tr class="header">
<th>LICH.INP</th>
<th>LICH.OUT</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>6</p>
<p>2 4 1 2 3 1</p>
<p>3 5 6 6 7 8</p></td>
<td><p>2</p>
<p>1 3 4 6 2 5</p></td>
</tr>
<tr class="even">
<td><p>15</p>
<p>55 75 12 35 14 50 14 70 90 100 120 250 610 300 260</p>
<p>50 160 24 50 16 50 20 60 80 110 120 240 500 260 280</p></td>
<td><p>12</p>
<p>3 4 2 5 7 6 1 8 9 10 11 12 14 15 13</p></td>
</tr>
</tbody>
</table>

#### Hướng Dẫn 

Sắp xếp theo thứ tự tăng dần của D\[i\]  
Chúng ta xét như sau: 

- Đầu tiên cho:  ``time = 0;``  
- Lấy thực hiện các việc theo trật tự tăng dần. Nhưng đến công việc nào mà Thời gian thực hiện nó sẽ vượt qua giới hạn D\[i\] của nó thì: tìm các công việc đã được xếp trước nó, công việc nào được thay thế bởi công việc này nếu thời gian thực hiện xong nó là nhỏ nhất.
  ```cpp
  #include <bits/stdc++.h>
  using namespace std;
  
  int n;
  pair < pair < int, int > , int > a[100000];
  priority_queue < pair < int, int >> q;
  bool mark[100000];
  
  int main() {
      freopen("LICH.INP", "r", stdin);
      freopen("LICH.OUT", "w", stdout);
      cin >> n;
      for (int i = 0; i < n; ++i) cin >> a[i].first.second;
      for (int i = 0; i\ < n; ++i) cin >> a[i].first.first;
      for (int i = 0; i < n; ++i) a[i].second = i + 1;
  
      sort(a, a + n);
      memset(mark, true, sizeof(mark));
  
      int total = 0;
      for (int i = 0; i < n; ++i) {
          total += a[i].first.second;
          q.push(make_pair(a[i].first.second, i));
          if (total > a[i].first.first) {
              pair < int, int > p = q.top();
              q.pop();
              total -= p.first;
              mark[p.second] = false;
          }
      }
  
      int dem = 0;
      for (int i = 0; i < n; ++i)
          if (!mark[i]) ++dem;
      cout << dem << endl;;
      for (int i = 0; i < n; ++i)
          if (mark[i]) cout << a[i].second << " ";
      for (int i = 0; i < n; ++i)
          if (!mark[i]) cout << a[i].second << " ";
      return 0;
  }
  ```



## V. Bài tập

### Bài 1. Vắt sữa

Vào một buổi sáng anh Bo sắp một đàn bò gồm n con bò để vắt sữa. Anh dự
kiến là vào sáng hôm đó, con bò thứ i có khả năng sẽ vắt được
a<sub>i</sub> lít sữa. Tuy nhiên đàn bò của anh có đặc tính là cứ mỗi
lần vắt sữa một con, những con còn lại trông thấy sợ quá nên sẽ bị giảm
sản lượng mỗi con 01 lít sữa. Nếu vắt sữa con bò thứ nhất, n-1 con còn
lại bị giảm sản lượng. Sau đó vắt sữa còn bò thứ hai thì n-2 con còn lại
bị giảm sản lượng… Bạn hãy giúp anh Bo tính xem thứ tự vắt sữa bò như
thế nào để số lượng sữa vắt được là nhiều nhất nhé.

#### Dữ liệu vào

Gồm 2 dòng

- Dòng thứ nhất là số nguyên n (1 ≤ n ≤ 100) là số lượng con bò.
- Dòng thứ hai gồm n số nguyên a<sub>1</sub>, a<sub>2</sub>, …, a<sub>n</sub> (1 ≤ a<sub>i</sub> ≤ 1000) là sản lượng sữa của các con bò.

#### Dữ liệu xuất

Là một số nguyên xác định số lít sữa nhiều nhất mà anh Bo có thể vắt được.

#### Ví dụ

<table>
<colgroup>
<col style="width: 75%" />
<col style="width: 24%" />
</colgroup>
<thead>
<tr class="header">
<th>VATSUA.INP</th>
<th>VATSUA.OUT</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>4</p>
<p>4 4 4 4</p></td>
<td>10</td>
</tr>
<tr class="even">
<td><p>4</p>
<p>2 1 4 3</p></td>
<td>6</td>
</tr>
<tr class="odd">
<td><p>12</p>
<p>3 4 2 5 7 6 1 8 9 10 11 12 14 15 13</p></td>
<td>42</td>
</tr>
<tr class="even">
<td><p>15</p>
<p>55 75 12 35 14 50 14 70 90 100 120 250 610 300 260</p></td>
<td>1952</td>
</tr>
</tbody>
</table>
- Trong test 1: Vắt sữa con bò 1 (được 4), lượng sữa còn lại là 3 3 3; vắt sữa con bò 2 (được 3), lượng sữa còn lại là 2 2, vắt sữa con bò 3 (được 2) và con bò 4 (được 1), tổng cộng 10.

- Trong test 2: vắt sữa con bò 1 (được 2), lượng sữa còn lại là 0 3 2; vắt sữa con bò 3 (được 3) và vắt sữa con bò 4 (được 1) tổng cộng 6.

#### Ý tưởng thuật toán

Ta sử dụng thuật toán tham lam, ở mỗi thời điểm ta chọn con bò còn nhiều
sữa nhất để vắt.

Đầu tiên, ta sắp xếp theo chiều giảm dần số lít sữa mà mỗi con bò có thể
vắt được.

Sau đó ta vắt từ con bò có nhiều sữa nhất đến khi không còn con bò nào
có thể vắt sữa, mỗi lần vắt sữa thì những con bò còn lại giảm đi 1 lít
sữa.

### Bài 2. Lập lịch sửa chữa ô tô

Một cơ sở sửa chữa ô tô có nhận n chiếc xe để sửa chữa. Do các nhân viên
làm việc quá lười nhác nên đã đến hạn trả cho khách hàng mà vẫn chưa
tiến hành sửa được chiếc xe nào. Theo hợp đồng đã ký kết từ trước, nếu
bàn giao xe thứ i quá hạn ngày nào thì sẽ phải trả thêm một khoản tiền
phạt là ai

Ông chủ cơ sở sửa chữa quyết định sa thải toàn bộ công nhân và thuê nhân
công mới. Với lực lượng mới này, ông ta dự định rằng để sửa chiếc xe
thứ i sẽ cần bi ngày. Vấn đề đặt ra đối với ông là phải lập lịch sửa
tuần tự các chiếc xe sao cho tổng số tiền bị phạt là ít nhất.

**Yêu cầu**: Hãy lập lịch sửa xe giúp cho ông chủ cơ sở sửa chữa ô tô.

#### Input

\- Dòng đầu tiên chứa số nguyên n (1≤ n≤ 10000).

\- Dòng thứ hai chứa n số nguyên dương a<sub>1</sub>, a<sub>2</sub>, …,
a<sub>n</sub> (1 ≤ a<sub>i</sub> ≤ 10000).

\- Dòng thứ ba chứa n số nguyên dương b<sub>1</sub>, b<sub>2</sub>, …,
b<sub>n</sub> (1 ≤ b<sub>i</sub> ≤ 100).

#### Output

\- Dòng đầu tiên ghi số tiền bị phạt tối thiểu

\- Dòng thứ hai ghi số hiệu các xe sẽ tiến hành sửa chữa, theo thứ tự từ
xe được sửa đầu tiên đến xe sửa sau cùng.

#### Ví dụ

<table>
<colgroup>
<col style="width: 52%" />
<col style="width: 47%" />
</colgroup>
<thead>
<tr class="header">
<th>Suaxe.inp</th>
<th>Suaxe.out</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>4</p>
<p>1 3 4 2</p>
<p>3 2 3 1</p></td>
<td><p>44</p>
<p>4 2 3 1</p></td>
</tr>
<tr class="even">
<td><p>10</p>
<p>6 5 1 4 10 1 7 1 6 7</p>
<p>2 3 2 2 1 3 2 1 2 3</p></td>
<td><p>351</p>
<p>5 7 1 9 10 4 2 8 3 6</p></td>
</tr>
</tbody>
</table>
#### Ý tưởng thuật toán


Đầu tiên xét các trường hợp đặc biệt như sau:

\- Giữa 2 xe có thời gian sửa chữa bằng nhau thì ta sẽ ưa tiên xe có
tiền phạt cao hơn được sửa trước.

\- Giữa 2 xe có cùng tiền phạt thì ta sẽ ưu tiên xe có thời gian sửa
nhanh hơn được sửa trước.

Từ đó có thể liên tưởng đến phương pháp tham lam như sau: Sắp các xe lại
theo A/B giảm dần, rồi lần lượt sửa các xe theo đúng thứ tự đó.

Chứng minh tính đúng đắn của phương pháp:

Để chứng minh cách làm trên là đúng, ta xét một lịch sửa xe bất kì,
trong đó tồn tại 2 xe i và i+1 có A<sub>i</sub>/B<sub>i</sub> \<
A<sub>i+1</sub>/B<sub>i+1</sub>. Cần chứng minh khi đổi vị trí 2 xe đó
thì tổng tiền phạt sẽ giảm.

Khi đổi vị trí 2 xe, chỉ có tiền phạt của 2 xe đó bị thay đổi, còn các
xe trước và sau đó vẫn giữ nguyên. Ta có:

X=(S+B<sub>i</sub>)A<sub>i</sub>+(S+B<sub>i</sub>+B<sub>i+1</sub>)A<sub>i+1</sub>
là tổng tiền phạt của 2 xe i và i+1 theo thứ tự ban đầu.

Y=(S+B<sub>i+1</sub>)A<sub>i+1</sub>+(S+B<sub>i+1</sub>+B<sub>i</sub>)A<sub>i</sub>
là tổng tiền phạt của 2 xe sau khi hoán đổi vị trí cho nhau. Với S là
thời gian để sửa tất cả các xe từ 1 đến i−1

Ta có X−Y=B<sub>i</sub>A<sub>i+1</sub>−B<sub>i+1</sub>A<sub>i</sub> \>
0 vì A<sub>i</sub>/B<sub>i</sub>\<A<sub>i+1</sub>/B<sub>i+1</sub>

Vậy X>Y

### Bài 3. Thang máy

Có n người đang đứng chờ trước một thang máy duy nhất tại tầng trệt
trong một tòa cao 2000 tầng, họ muốn đi đến các tầng trong tòa nhà. Các
tầng của cao ốc được đánh số 1, 2, 3, 4, …, 2000. Tầng trệt là tầng 1.
Người thứ i muốn đi đến tầng ai. Thang máy chỉ chở được k người cùng
lúc. Thời gian thang máy đi từ tầng x đến tầng y là \|x – y\| giây. Hãy
tính thời gian tối thiểu để thang máy có thể vận chuyển hết n người đến
tầng mà họ mong muốn và thang máy quay trở lại tầng trệt. (giả sử thời
gian ra vào thang máy là không đáng kể)

#### Dữ liệu nhập

Gồm 2 dòng

-Dòng thứ nhất là 2 số nguyên n, k cách nhau một khoảng trắng ( 1
<u>\<</u> n, k <u>\<</u> 2000 )

-Dòng thứ 2 gồm n số nguyên a<sub>i</sub>, mỗi số cách nhau một khoảng
trắng (2 <u>\<</u> a<sub>i</sub> <u>\<</u> 2000)

#### Dữ liệu xuất

-Là một số nguyên xác định thời gian tối thiểu để đạt được mục đích

#### Ví dụ

<table>
<colgroup>
<col style="width: 52%" />
<col style="width: 47%" />
</colgroup>
<thead>
<tr class="header">
<th>thangmay.inp</th>
<th>thangmay.out</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>3 2</p>
<p>2 3 4</p></td>
<td>8</td>
</tr>
</tbody>
</table>

Trong test 1:

-Lần thứ nhất chở 2 người lên tầng 3, 4 và quay lại trệt: 6 giây

-Lần thứ hai chở 1 người lên tầng 2 và quay lại trệt: 2 giây

#### Ý tưởng thuật toán:

Sử dụng thuật toán tham lam

Sắp xếp mảng a theo chiều tăng dần

Vì mỗi lần vận chuyển chỉ chở được tối đa k người

Để có được kết quả tối ưu, ở lần vận chuyển thứ 1 ta sẽ vận chuyển n%k
người đầu tiên trước, sau đó mỗi lần quay lại vận chuyển k người cho đến
khi vận chuyển hết.

### Bài 4. Xóa số

Xét dãy số: số thứ i được tạo bởi việc ghép i số nguyên tố đầu tiên lại.
Theo đó, số thứ n có tính chất này được tạo thành bằng cách ghép số
nguyên tố thứ nhất, thứ hai, ..., cho đến thứ n theo thứ tự từ trái sang
phải. Các số đầu tiên của dãy số có tính chất này là:

2, 23, 235, 2357, 235711,...

Gọi A(n) là số thứ n của dãy.

Tìm cách xóa k chữ số ra khỏi số A(n) sao cho số còn lại thu được là lớn
nhất có thể.

#### Input

Vào từ tệp xoaso.inp 2 số n và k với 1 ≤ n ≤ 50000 và k không quá
số chữ số của n

#### Output

Ghi ra tệp xoaso.out gồm 1 dòng duy nhất là kết quả

#### Ví dụ

| xoaso.inp | xoaso.out          |
|-----------|--------------------|
| 5 4       | 71                 |
| 15 8      | 771923293137414347 |

### Bài 5: NHGA - Nhà gần nhất

Trên một con đường mới mở đã xuất hiện lác đác một số căn nhà vừa xây
xong. Người ta đánh địa chỉ bằng cách tính khoảng cách từ vị trí của căn
nhà đến đầu đường theo đơn vị mét. Biết địa chỉ các căn nhà, hãy tìm
khoảng cách giữa hai nhà gần nhau nhất.

#### Dữ liệu vào
Gồm 2 dòng

\- Dòng thứ nhất là số nguyên n biểu thị số lượng các căn nhà (2\<= n
\<= 10<sup>5</sup>)

\- Dòng thứ hai gồm n số nguyên a<sub>1</sub>, a<sub>2</sub>,
a<sub>3</sub>, ... a<sub>n</sub>, mỗi số cách nhau một khoảng trắng là
địa chỉ của n căn nhà. ( 0\<= a<sub>i</sub>\<= 10<sup>9</sup>). Dữ liệu
cho đảm bảo không có 2 địa chỉ nào trùng nhau.

#### Dữ liệu ra:

\- Là số nguyên duy nhất cho biết khoảng cách giữa hai căn nhà gần nhau
nhất.

#### Ví dụ

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 49%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Input</strong></th>
<th><strong>Output</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>3<br />
3 1 6</td>
<td>2</td>
</tr>
<tr class="even">
<td>3<br />
9 3 6</td>
<td>3</td>
</tr>
</tbody>
</table>

### Bài 6: TILE - Chồng gạch

  Nam có n viên gạch được đánh số từ 1 đến n. Các viên gạch có độ cứng
lần lượt là a<sub>1</sub>, a<sub>2</sub>,..., a<sub>n</sub>. Một viên
gạch có độ cứng x nghĩa là Nam có thể chồng lên trên viên gạch đó tối đa
x viên gạch khác, nếu chồng nhiều hơn thì viên gạch đó bị vỡ. Hỏi Nam có
thể sắp được chồng gạch cao nhất là bao nhiêu?

#### Dữ liệu nhập:

\- Dòng đầu tiên là số nguyên *n* (1 ≤ *n* ≤ 100) - là số viên gạch.

\- Dòng tiếp theo gồm n số nguyên a<sub>1</sub>, a<sub>2</sub>,...,
a<sub>n</sub> (0 ≤ a<sub>i</sub> ≤ 100) mỗi số cách nhau một khoảng
trắng.

#### Dữ liệu xuất
- Là số nguyên xác định chiều cao cao nhất của chồng
gạch mà Nam sắp được.

#### Ví dụ

<table style="width:100%;">
<colgroup>
<col style="width: 13%" />
<col style="width: 16%" />
<col style="width: 16%" />
<col style="width: 38%" />
<col style="width: 16%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Input</strong></th>
<th><strong>Output</strong></th>
<th></th>
<th><strong>Input</strong></th>
<th><strong>Output</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>3 <br />
1 2 1</td>
<td>3</td>
<td></td>
<td>6 <br />
0 0 0 0 0 0</td>
<td>1</td>
</tr>
</tbody>
</table>

### 


### Bài 7: KIVU - Khiêu vũ**

  Trong lớp học có n bạn nam và m bạn nữ. Các bạn nam có chiều cao là
a<sub>1</sub>, a<sub>2</sub>, ..., a<sub>n</sub>. Các bạn nữ có chiều
cao là b<sub>1</sub>, b<sub>2</sub>, ..., b<sub>m</sub>. Nhân dịp lễ
tổng kết cuối năm, cả lớp dự định tổ chức buổi khiêu vũ nhưng có điều
kiện là trong một đôi khiêu vũ bất kỳ, bạn nam phải ***cao hơn*** bạn
nữ. Và mỗi bạn không tham gia quá 1 đôi khiêu vũ.

       Hãy tính số lượng cặp đôi nhiều nhất thỏa mãn yêu cầu trên.

#### Dữ liệu nhập
Gồm 3 dòng

\- Dòng thứ nhất là hai số n, m mỗi số cách nhau một khoảng trắng (1 ≤
n, m ≤ 10<sup>5</sup>)

\- Dòng thứ hai gồm n số nguyên a<sub>1</sub>, a<sub>2</sub>, ...,a<sub>n</sub> là chiều cao các bạn nam (1 ≤ a<sub>i</sub> ≤
10<sup>9</sup>)

\- Dòng thứ ba gồm m số nguyên b<sub>1</sub>, b<sub>2</sub>, ...,
b<sub>m</sub> là chiều cao các bạn nữ (1 ≤ b<sub>i</sub> ≤
10<sup>9</sup>)

#### Dữ liệu xuất
Số lượng đôi khiêu vũ nhiều nhất tính được.

#### Ví dụ

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 49%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Input</strong></th>
<th><strong>Output</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>3 2<br />
3 2 1<br />
2 3</td>
<td>1</td>
</tr>
<tr class="even">
<td>3 3<br />
4 3 4<br />
2 2 1</td>
<td>3</td>
</tr>
</tbody>
</table>

### Bài 8: KSAN - Khách sạn

An bắt đầu thực hiện công việc kinh doanh của mình. Cậu ta quyết định sẽ
mở một khách sạn nhỏ. Cậu ta nhận được **N** đơn đặt hàng của N khách
hàng, khách hàng thứ i có thời điểm đến là T<sub>i</sub> và thời gian
thuê phòng là D<sub>i</sub>. Các khách hàng chỉ muốn ở một mình một
phòng. An không muốn từ chối bất cứ yêu cầu nào nhưng cũng không muốn
xây quá nhiều phòng, vì cậu ta chỉ mới bắt đầu kinh doanh nên kinh phí
không có nhiều. Hãy giúp cậu ta tính xem cần xây ít nhất bao nhiêu phòng
để có thể phục vụ cho N khách hàng trên.

#### Dữ liệu vào
Dòng đầu tiên chứa một số nguyên dương N - số lượng
khách hàng. Dòng thứ 2 chứa N số nguyên dương, số thứ i là thời điểm đến
của khách hàng thứ i. Dòng thứ 3 chứa N số nguyên dương, số thứ i là
thời gian thuê của khách hàng thứ i.

#### Dữ liệu xuất 
Một số nguyên dương duy nhất là số phòng ít nhất cần
xây dựng.

**Giới hạn:**

-   1 ≤ N ≤ 10<sup>5</sup>

-   1 ≤ T<sub>i</sub>, D<sub>i</sub> ≤ 10<sup>9</sup>

#### **Ví dụ**

<table>
<colgroup>
<col style="width: 48%" />
<col style="width: 51%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Input</strong></th>
<th><strong>Output</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>3<br />
1 2 3<br />
3 3 3</td>
<td>3</td>
</tr>
</tbody>
</table>

### Bài 9: ACM - ACM

An là môt người rất đam mê lập trình, đặc biệc là các thuật toán. Cậu
ta đã quyết tâm tập luyện rất nhiều và đã trở thành một ACMer rất mạnh.
Năm 2020, cậu tham gia kì thi **ACM-ICPC Vietnam National Programming
Contest**. An mạnh đến mức mà cậu ta có thể xác định được mình sẽ mất
chính xác bao nhiêu thời gian để giải được bài thứ i và đặc biệt là cậu
ta chỉ cần submit đúng một lần duy nhất là có thể Accepted, vấn đề còn
lại chỉ đơn giản là cậu ta phải chọn một thứ tự giải quyết các bài toán
sao cho tổng thời gian penalty là thấp nhất. Tổng thời gian penalty
trong kì thi ACM được tính như sau: nếu trước khi giải được bài thứ i,
tổng thời gian penalty là **X** và bài thứ i được giải vào thời điểm
**Y** tính từ lúc bắt đầu kì thi thì tổng thời gian penalty sau khi
giải được bài thứ i là **(X + Y)**. Tuy rất giỏi trong việc giải quyết
các bài toán nhưng việc chọn được thứ tự giải quyết các bài toán sao cho
tối ưu thì An lại không thể tính toán được (trớ trêu thật). Là
một đồng đội của An, bạn hãy giúp cậu ta chọn được thứ tự tốt nhất để
team của mình có thể đạt được thứ hạng cao nhất nhé.

#### Dữ liệu nhập
Dòng đầu tiên chứa một số nguyên dương **N** - số
lượng bài tập của kì thi (1 ≤ N ≤ 10<sup>5</sup>). Dòng thứ 2 chứa N số
nguyên dương **A<sub>i</sub>** - thời gian cần để An giải quyết bài toán
thứ i (1 ≤ **A<sub>i</sub>** ≤ 10<sup>9</sup>).

#### Dữ liệu xuất 
Một số nguyên duy nhất là tổng thời gian nhỏ nhất cần
tìm.

#### **Ví dụ**

<table>
<colgroup>
<col style="width: 46%" />
<col style="width: 53%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Input</strong></th>
<th><strong>Output</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>2<br />
4 2</td>
<td>8</td>
</tr>
</tbody>
</table>
\- Làm theo thứ tự 1 - 2: thời điểm giải xong bài đầu tiên là 4,
thời điểm giải xong bài thứ 2 là 6 (giải từ phút thứ 5 và giải xong
trong 2 phút), tổng thời gian là  4 + 6 =10

 - Làm theo thứ tự 2 - 1: thời điểm giải xong bài đầu tiên là 2, thời điểm giải xong bài thứ 2 là 6, tổng thời gian là 2 + 6 = 8

Vậy tổng thời gian nhỏ nhất là 8

### Bài 10: HISO - Hiệu số

Cho một dãy n số nguyên a<sub>1</sub>, a<sub>2</sub>, ..., a<sub>n</sub>. Hãy tìm hai chỉ số i, j sao cho i \< j và hiệu a<sub>j</sub> - a<sub>i</sub> là lớn nhất.

#### Dữ liệu vào:
Gồm 2 dòng

-  Dòng 1: là số nguyên n (2 ≤ n ≤ 10<sup>5</sup>)       

-  Dòng 2: gồm n số nguyên a<sub>1</sub>, a<sub>2</sub>, ..., a<sub>n</sub> (0 ≤ a<sub>i</sub> ≤ 10<sup>9</sup>)

#### Dữ liệu xuất
Là giá trị lớn nhất của hiệu a<sub>j</sub> - a<sub>i</sub>.

#### Ví dụ

<table>
<colgroup>
<col style="width: 20%" />
<col style="width: 23%" />
<col style="width: 14%" />
<col style="width: 20%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>Input</strong></th>
<th><strong>Output</strong></th>
<th></th>
<th><strong>Input</strong></th>
<th><strong>Output</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>3<br />
1 2 3</td>
<td>2</td>
<td></td>
<td>4<br />
2 5 1 3</td>
<td>3</td>
</tr>
</tbody>
</table>
