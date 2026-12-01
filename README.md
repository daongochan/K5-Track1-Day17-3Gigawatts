# K5-Track1-Day17-3Gigawatts

Bài nộp nhóm **3Gigawatts** — **Lab Ngày 17: Reverse từ Solution về Pain/JTBD Hypothesis, Thực hành Problem Interview (The Mom Test) & Tổng hợp Insight**.

> **Trạng thái kiểm chứng (Luật #6):** Kết quả 3 cuộc phỏng vấn thực hành ở buổi này dùng để đối chiếu bước đầu với giả thuyết của nhóm — **chưa đủ để kết luận đã kiểm chứng (**`not validated yet`**)**.

---

## 1. Case đã chọn & Hồ sơ nhóm

- **Tên nhóm:** **3Gigawatts** — Xem danh sách thành viên chi tiết tại [TEAM.md](./TEAM.md) (`Đào Ngọc Hân - 2A202603779`, `Vũ Quốc Đạt - 2A202603515`, `Trần Trung Kiên - 2A202604014`).
- **Case đã chọn (giữ xuyên suốt Ngày 17 → 19):** **Làn mở — Thư viện ảnh điện thoại: Phân loại và đặt nhắc từ ảnh chụp màn hình**
- **Danh mục hồ sơ phỏng vấn của 3 thành viên trong thư mục** `interview/`**:**

| Thành viên | Mã học viên | Interview Record (`notes`) | Bản ghi âm / Link (`recording`) | Bản gỡ băng nguyên văn (`transcript`) |
| :--- | :---: | :--- | :--- | :--- |
| **Đào Ngọc Hân** | `2A202603779` | [2A202603779-notes.md](./interview/2A202603779-notes.md) | [2A202603779-recording-link.md](./interview/2A202603779-recording-link.md) | [2A202603779-transcript.md](./interview/2A202603779-transcript.md) |
| **Vũ Quốc Đạt** | `2A202603515` | [2A202603515-notes.md](./interview/2A202603515-notes.md) | [2A202603515-recording-link.md](./interview/2A202603515-recording-link.md) | [2A202603515-transcript.md](./interview/2A202603515-transcript.md) |
| **Trần Trung Kiên** | `2A202604014` | [2A202604014-notes.md](./interview/2A202604014-notes.md) | [2A202604014-recording-link.md](./interview/2A202604014-recording-link.md) | [2A202604014-transcript.md](./interview/2A202604014-transcript.md) |

*(Ghi chú: Nếu thành viên nộp trực tiếp file* `.m4a`*/*`.mp3`*/*`.mp4` *vào* `interview/`*, cập nhật link cột Recording sang tên file tương ứng).*

---

## 2. Problem Hypothesis Brief (Chặng 1)

### 2.1. Solution — Gỡ solution khỏi hình thức cụ thể

- **Case đã chọn:** **Làn mở — Thư viện ảnh điện thoại: Phân loại và đặt nhắc từ ảnh chụp màn hình**
- **Solution directive (viết đúng mẫu chuẩn Làn mở — chỉ mô tả solution, không nêu trước problem/JTBD/outcome):**
  > Trong ứng dụng Thư viện ảnh trên điện thoại, mỗi khi người dùng chụp màn hình, AI đọc chữ và hình ảnh trong tấm ảnh vừa chụp để: 1. Xác định loại nội dung trong ảnh (như lịch hẹn, biên lai, đường dẫn, tài liệu hoặc mặt hàng). 2. Trích xuất thông tin ngày giờ, địa điểm hoặc đường dẫn có trong ảnh. 3. Tạo thẻ thao tác tương ứng ngay dưới ảnh (như đặt lời nhắc, thêm vào lịch hoặc mở đường dẫn). 4. Gửi thông báo nhắc vào thời điểm trích xuất được và cho phép xoá ảnh ngay trên thông báo.

| Thành phần | Solution đã mô tả |
| :--- | :--- |
| **Trigger** | Người dùng vừa chụp một ảnh màn hình mới trên điện thoại |
| **Input** | Hình ảnh và văn bản xuất hiện trong tấm ảnh chụp màn hình |
| **AI action** | Phân loại nội dung ảnh, trích xuất ngày giờ/địa điểm/đường dẫn và tạo thẻ thao tác |
| **Output** | Nhãn phân loại, thẻ thao tác nhanh dưới ảnh và thông báo nhắc theo thời điểm trích xuất |
| **User control** | Người dùng bấm xác nhận đặt nhắc/thêm lịch, chỉnh sửa, bỏ qua hoặc xoá ảnh ngay trên thông báo |

- **Người phù hợp để phỏng vấn:** Trong bảy ngày gần đây đã chụp màn hình điện thoại để lưu lại một thông tin, rồi sau đó cần mở ra xem hoặc dùng lại.
- **Capability trung tính** *(bỏ tên nút bấm, giao diện, màn hình và công nghệ AI)*:
  > Khả năng giữ lại "ý định hành động" nằm trong một mảnh thông tin vừa được ghi nhận vội ở dạng tĩnh ($t_1$) và đưa thông tin đó quay trở lại đúng thời điểm người dùng có thể thực sự thực hiện hành động ($t_2$), mà không làm gián đoạn mạch việc lúc ghi nhận.

---

### 2.2. Change — Chuỗi thay đổi được kỳ vọng

**Chuỗi mắt xích ngầm định:**

`Solution (Hiện thẻ thao tác ở t₁ & thông báo nhắc ở t₂ — Output)` → `User dừng lại xác nhận ý định cần nhắc ở t₁ và nhận ra việc cần làm cùng đủ ngữ cảnh ở t₂` → `User thực sự mở thông báo và hoàn tất hành động ngoài đời thực trước hạn` → `Outcome: Việc lưu tạm qua ảnh chụp màn hình được giải quyết đúng hạn, không bị bỏ quên hay thất lạc`

**Các thay đổi hành vi / trạng thái được kỳ vọng (và điểm có nguy cơ gãy):**

1. **Tại thời điểm chụp ($t_1$ — Thay đổi thói quen lưu vội):** Bình thường user chụp màn hình (mất < 1 giây) chính là để *trì hoãn việc xử lý sang lúc khác mà không đứt mạch việc hiện tại*. Giải pháp đang ngầm đòi hỏi user chuyển từ **"chụp vô thức rồi cất đi ngay"** sang **"mở ảnh/nhìn thẻ thao tác, kiểm tra thông tin trích xuất và ra quyết định đặt nhắc ngay tại chỗ"** (chấp nhận dừng mạch việc 3–5 giây và không bị lờ đi do thói quen bỏ qua thông báo lặp lại từ những ảnh chụp không cần nhắc như meme, bill, ảnh gửi bạn).
2. **Tại thời điểm nhận nhắc ($t_2$ — Thay đổi từ thấy thông báo sang hành động thật):** Khi thông báo hiện lên (**Output**), user không quẹt bỏ theo phản xạ lúc đang bận mà phải mở lại ảnh, nắm đủ ngữ cảnh (link, địa điểm, yêu cầu) và có **đủ thời gian chuẩn bị** trước hạn chót để bắt tay vào làm việc thật.
3. **Từ hành động đến kết quả cuối (Outcome):** Công việc gốc (điền form, nộp bài, thanh toán, có mặt đúng giờ...) thực sự hoàn tất và ảnh tạm được dọn đi. **Nếu gãy hành vi:** Nếu user phớt lờ thẻ ở $t_1$, hoặc ở $t_2$ thông báo hiện lên lúc user đang bận / quá sát giờ không kịp chuẩn bị / thông tin trong ảnh tĩnh đã đổi lịch trên thực tế → hệ thống vẫn tạo ra **Output** nhưng **Outcome = 0**.

---

### 2.3. Actor — Các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| :--- | :--- | :--- | :--- |
| **1. Học viên / người làm việc nhóm dùng ảnh chụp màn hình làm "bộ nhớ tạm" cho việc có hạn** *(Direct User & Pain Owner)* | Đang học trên lớp, đi đường hoặc làm việc khác thì thấy thông báo lịch thi, deadline, form đăng ký trên chat/LMS nên chụp màn hình vội để xử lý sau. | Quên bẵng tấm ảnh đã chụp hoặc lẫn vào hàng trăm ảnh khác; nhớ ra khi đã quá sát giờ hoặc trễ hạn → mất điểm, lỡ đăng ký, cuống cuồng xử lý phút chót. | Giữ được mạch việc đang làm lúc chụp mà vẫn quay lại hoàn thành đúng việc, đúng hạn về sau. |
| **2. Người chụp màn hình để lưu tài liệu tham khảo không hạn hoặc gửi/đối chiếu tức thời** *(Direct User dễ chịu tác động phụ)* | Chụp slide bài giảng chưa hiểu kịp để tối đọc lại, chụp bill chuyển khoản, meme hoặc lỗi màn hình để gửi ngay trong vài phút. | Không cần nhắc theo giờ cố định (hoặc ảnh không có ngày giờ để trích xuất); nếu lần nào chụp cũng bật thẻ đặt nhắc sẽ bị làm phiền, gây nhiễu (*banner blindness*). | Hưởng lợi nhẹ ở khâu phân loại/tìm lại ảnh theo chủ đề nếu không bị ép đặt nhắc. |
| **3. Đồng đội cùng nhóm / Lớp trưởng / Giảng viên & TA / Ban tổ chức** *(Indirect Stakeholder chịu hậu quả liên đới)* | Gửi thông báo lịch hẹn, form khảo sát, phân công bài nhóm qua Zalo/email và chờ các thành viên thực hiện đúng hạn. | Thành viên quên lịch hoặc quên điền form khiến tiến độ chung của nhóm bị trễ, phải tốn công nhắn tin nhắc lại từng người hoặc xử lý ngoại lệ. | Giảm tỷ lệ trễ hạn, đỡ tốn công đôn đốc thủ công và đảm bảo tiến độ chung. |

- **Actor nhóm chọn để điều tra trước:** **Học viên trong lớp thường nhận các thông tin cần hành động (lịch thi, deadline, link form, việc nhóm) khi đang bận học/di chuyển và có thói quen chụp màn hình làm "bộ nhớ tạm".**
- **Vì sao chọn nhánh này thay vì actor khác:** Đây là nhóm vừa trực tiếp thực hiện thao tác chụp màn hình (người quyết định có thay đổi hành vi ở $t_1$ và $t_2$ hay không), vừa trực tiếp gánh hậu quả rõ rệt (trễ hạn, mất điểm, ảnh hưởng bài nhóm), đồng thời có mặt ngay tại lớp học để tuyển đúng người phỏng vấn ở Chặng 3 và thử prototype ở Ngày 19.

---

### 2.4. Situation & Job — User đang cố làm gì trong tình huống nào?

- **Tình huống bắt đầu (Trigger thực tế ngoài đời):** Đang ngồi nghe giảng trên lớp, đang họp online hoặc đang di chuyển (tay và sự tập trung đang bận vào việc chính) thì thấy một thông báo quan trọng lướt qua (lịch thi cuối kỳ, hạn nộp bài/điền form nhóm kèm link hoặc phòng học).
- **→ User muốn hoàn thành việc gì:** Giữ lại ngay đầu việc và thông tin chi tiết đó mà không làm đứt quãng buổi học/việc đang làm, đồng thời đảm bảo mình sẽ nhớ và xử lý kịp trước hạn.
- **→ Hiện tại họ làm như thế nào:** Mở nhanh màn hình thông báo/slide, bấm chụp màn hình (< 1 giây) rồi lập tức cất máy hoặc quay lại nghe giảng/di chuyển tiếp, tự nhủ *"lát rảnh sẽ xem lại"*.
- **→ Điểm bắt đầu gặp vướng mắc:** Tấm ảnh nằm im trong thư viện ảnh và nhanh chóng bị trôi xuống dưới các ảnh chụp khác (slide bài giảng, bill, ảnh cá nhân); khi rảnh tay user không còn nhớ mình từng chụp việc đó, hoặc đến sát giờ mới sực nhớ và phải lội ngược thư viện ảnh / nhóm chat để tìm lại ngữ cảnh.

**Mô tả Situation & Job:**

> Khi **đang bận nghe giảng hoặc di chuyển mà bắt gặp một thông tin cần phải hành động về sau (như lịch thi, hạn điền form, việc nhóm)**, **học viên** đang cố **ghi giữ nhanh đầu việc đó mà không làm gián đoạn việc hiện tại để xử lý đúng lúc sau này** bằng cách **chụp màn hình điện thoại lưu tạm vào thư viện ảnh**.

**JTBD Hypothesis:**

> Khi **đang tập trung vào một việc dở dang mà bắt gặp một thông tin đòi hỏi phải hành động vào thời điểm sau**, tôi muốn **gửi gắm thông tin và ý định hành động đó ngay lập tức mà không phải dừng việc đang làm**, để có thể **quay lại chuẩn bị và hoàn thành kịp thời trước hạn mà không bị bỏ sót hay trễ việc**.

---

### 2.5. Pain — Các cách giải thích cạnh tranh

- **Pain Hypothesis A (Rào cản chìm lấp & thụ động của kho ảnh chung — khớp giả định gốc):**
  > Khi **đang bận học/di chuyển mà chụp màn hình để lưu tạm một đầu việc có thời hạn (lịch thi, deadline, form)**, **học viên** gặp khó khăn trong việc **nhớ và mở lại đúng thông tin đó kịp lúc cần xử lý** vì **tấm ảnh lưu tạm là dữ liệu tĩnh nằm lẫn lộn chung dòng thời gian với hàng chục ảnh cá nhân, meme, slide khác và chìm khuất ngay sau khi tắt màn hình**, dẫn đến **việc quên bẵng mình từng lưu việc đó, đến sát giờ hoặc quá hạn mới biết, hoặc phải tốn công lên web/Zalo tra cứu lại từ đầu dù trong máy đã có sẵn ảnh**.
- **Pain Hypothesis B — Cách giải thích cạnh tranh (Rào cản mức ưu tiên/kênh nhắc xã hội & thiếu ngữ cảnh thao tác):**
  > Khi **đã chụp màn hình một thông tin để xử lý sau**, **học viên** không quay lại hành động từ tấm ảnh đó **không phải vì bị trôi hay quên giờ**, mà vì **(1) với việc thực sự quan trọng thì họ vốn tự nhớ hoặc đã có nhóm chat Zalo nhắc lại sát giờ, còn việc bị bỏ quên trong ảnh thực chất là việc ưu tiên thấp họ chủ động trì hoãn; đồng thời (2) bức ảnh tĩnh bị cắt rời khỏi ngữ cảnh gốc (không bấm thẳng được link, thiếu thông tin liên quan ngoài khung chụp)**, dẫn đến **dù có nhìn thấy lại tấm ảnh họ vẫn ngại thao tác hoặc vẫn phải mở lại app gốc để làm**.
- **Giả thuyết nhóm chọn để điều tra trước:** **A** *(đặt trong thế đối trọng trực tiếp với B)*
- **Lý do chọn:** **Pain A** là giả định sống còn đứng sau *Solution Directive* ban đầu. Nếu thực tế phỏng vấn cho thấy học viên không hề quên/trễ vì ảnh bị chìm mà rơi vào **Pain B** (việc quan trọng đã có nhóm Zalo nhắc, còn ảnh bỏ xó là do lười hoặc thiếu ngữ cảnh ngoài ảnh), toàn bộ hướng giải pháp "nhắc việc từ ảnh chụp màn hình" sẽ mất giá trị và buộc nhóm phải đổi hướng sớm.

---

### 2.6. Evidence Map — Điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn (Supporting signals) | Evidence làm nhóm nghi ngờ hoặc bác bỏ (Disconfirming signals) |
| :--- | :--- | :--- |
| **Situation có thật** | Học viên mở thư viện ảnh 7 ngày qua chỉ ra được ngay các tấm ảnh chụp thông báo lịch thi, deadline, form đăng ký lúc đang ngồi học hoặc đang di chuyển. | Ảnh chụp màn hình 7 ngày qua hầu hết chỉ là meme, bill chuyển khoản gửi ngay cho bạn, hoặc slide bài giảng không gắn với hạn hành động nào. |
| **Pain có ý nghĩa** | Từng quên bẵng việc đã chụp trong ảnh, hoặc lúc cần dùng (VD: xem phòng thi/lịch thi) phải cuộn tìm lâu đến mức thà mở lại web trường / lội lại Zalo tra từ đầu dù ảnh đã nằm sẵn trong máy. | Luôn nhớ rõ mình đã chụp gì; lúc cần chỉ mất 2–3 giây mở album Screenshots ra xem là xong, không thấy phiền. |
| **Workaround tồn tại** | Phải tự xoay xở bằng cách chuyển tiếp ảnh vào Zalo *Cloud của tôi*, đặt báo thức tay, ghi đè ra giấy/Notes, hoặc để nguyên màn hình không dám tắt app. | Chỉ chụp màn hình bình thường, không dùng thêm bất kỳ cách tự nhắc nào mà vẫn hoàn thành mọi việc êm xuôi. |
| **Consequence tồn tại** | Đã từng trễ hạn điền form, nộp muộn, suýt nhầm phòng/giờ thi, làm ảnh hưởng nhóm hoặc bị cuống cuồng xử lý phút chót vì phát hiện quá sát deadline. | Những ảnh bị bỏ quên chưa bao giờ gây thiệt hại gì (vì việc quan trọng thật thì luôn nhớ hoặc có bạn bè trong nhóm nhắc hộ trước hạn). |
| **Pattern có lặp** | Trong điện thoại đang tồn đọng hàng chục tấm ảnh chụp màn hình kiểu "lưu tạm để làm sau" lặp đi lặp lại qua nhiều tuần học. | Chỉ xảy ra hy hữu 1 lần duy nhất do hôm đó điện thoại hết pin hoặc sự cố cá biệt. |

---

### 2.7. Chốt Problem Hypothesis & Solution Parking Lot

- **Problem Hypothesis nhóm mang sang Chặng 2:**
  > **Học viên có lịch học/nhóm bận rộn** khi bắt gặp thông tin cần hành động về sau (lịch thi, deadline, form) lúc đang nghe giảng hoặc di chuyển thường chụp màn hình để giữ việc trong `< 1 giây`, nhưng vì **ảnh lưu tạm bị chìm thụ động giữa kho ảnh chung mà không gắn với thời điểm cần làm**, họ **quên mất sự tồn tại của đầu việc đó hoặc phải tra cứu lại từ đầu khi sát/quá hạn**.
- **Điều gì phải đúng để giả thuyết đứng vững:**
  > 1. Học viên thực sự dùng chụp màn hình để lưu các việc **có hạn cần làm sau** (chứ không chỉ chụp bill/meme gửi ngay hoặc chụp tài liệu đọc tham khảo).
  > 2. Khoảng đứt gãy thực sự nằm ở việc **quên bẵng tấm ảnh / khó lục lại đúng lúc**, gây ra hậu quả thật (sát giờ mới cuống cuồng, trễ việc, phải mở web/Zalo tra lại dù đã chụp ảnh).
  > 3. Các kênh sẵn có (như tin nhắn nhắc trên nhóm Zalo) chưa đủ để ngăn sự cố đó xảy ra.
- **Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
  > Phỏng vấn thực tế cho thấy **Pain B đúng hơn Pain A**: Học viên hoàn toàn nhớ các việc quan trọng (hoặc luôn được nhóm chat nhắc kịp), còn những tấm ảnh chụp màn hình không được mở lại chỉ là việc vặt ưu tiên thấp mà họ **chủ động lười/bỏ qua**, hoặc mở ảnh ra vẫn vô dụng vì thiếu link/ngữ cảnh gốc.

#### Solution Parking Lot *(6 hướng đã đỗ lại — có 2 hướng hoàn toàn không sử dụng AI)*

| STT | Hướng giải quyết có thể có (để tạm qua một bên trước khi phỏng vấn) | AI / Không sử dụng AI |
| :---: | :--- | :---: |
| 1 | **Solution gốc từ đề bài:** AI phân loại ảnh chụp màn hình, trích xuất ngày giờ/địa điểm/link để hiện thẻ thao tác dưới ảnh và bắn thông báo nhắc đúng hạn. | AI |
| 2 | **Tự động đặt nhắc ngầm (Opt-out):** AI tự nhận diện ảnh có deadline và lên lịch nhắc mặc định không bắt user dừng lại bấm xác nhận lúc đang bận ở $t_1$ *(ý tưởng từ Đạt)*. | AI |
| 3 | **Gom giỏ việc cuối ngày từ ảnh chụp:** Cuối mỗi tối AI quét các ảnh chụp màn hình mới chưa mở lại trong ngày để tóm tắt thành 1 bản tin ngắn nhắc xử lý. | AI |
| 4 | **Nhắc kiểm tra ảnh chụp chưa mở theo bộ đếm giờ cố định:** Người dùng tự chọn 1 khung giờ rảnh cố định trong ngày (VD: 21:00 tối), ứng dụng Thư viện ảnh tự đẩy thông báo nhắc xem lại toàn bộ ảnh chụp màn hình mới chụp trong ngày để giải quyết hoặc đặt lịch tiếp *(ý tưởng từ Kiên)*. | **Không sử dụng AI** |
| 5 | **Thông báo nhắc đơn giản sau $X$ giờ nếu ảnh chụp màn hình chưa từng được mở xem lại:** Hễ có ảnh chụp màn hình mới mà sau 3 tiếng chưa mở ra lần nào thì đẩy 1 thông báo nhắc kiểm tra *(ý tưởng từ Hân — chỉ dùng trạng thái đã mở/chưa mở, không cần AI đọc ảnh)*. | **Không sử dụng AI** |
| 6 | **Nút gạt thủ công "Ghim ra Màn hình khoá / Kho Tạm giữ 24h":** Ngay thanh thu nhỏ lúc vừa chụp màn hình, thêm 1 nút bấm gạt ảnh đó ra thẳng màn hình khoá làm giấy nhớ trực quan tách khỏi kho ảnh cá nhân. | **Không sử dụng AI** |

---

## 3. Conversation Guide (Bản nhóm đã dùng để phỏng vấn — Chặng 2)

### 3.1. Big 3 — Ba điều quan trọng nhất cần học

| STT                         | Điều cần học                                                                                                                                                                                                                          | Evidence cần tìm (Hành vi / Sự kiện quá khứ)                                                                                                                                              | Điều gì khiến nhóm xem lại giả thuyết?                                                                                                                                          |
| :-------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1**                       | **Bối cảnh lưu tạm & Bản chất thông tin trong ảnh ($t_1$):** Học viên thực sự chụp màn hình để lưu loại việc gì và vì sao lúc đó họ không xử lý ngay?                                                                                 | Câu chuyện cụ thể trong 7 ngày qua về khoảnh khắc bấm chụp (đang làm gì, chụp lịch thi/deadline/form hay chỉ chụp meme/bill/slide đọc tham khảo).                                         | Đa số ảnh chụp trong tuần chỉ để gửi ngay cho bạn trong vài giây hoặc lưu slide/tài liệu không gắn với bất kỳ hạn hành động nào.                                                |
| **2**                       | **Hành trình tìm lại thông tin & Workaround hiện tại ($t_2$):** Sau khi chụp xong, họ đã quay lại sử dụng tấm ảnh đó bằng cách nào và tốn bao nhiêu công sức?                                                                         | Trình tự thực tế lúc cần dùng lại: mở kho ảnh cuộn tìm bao lâu, có phải gửi sang Zalo *Cloud của tôi* / đặt báo thức tay, hay bỏ cuộc lên web/Zalo tra lại từ đầu dù trong máy đã có ảnh. | User mở mục Screenshots lấy thông tin trong 2–3 giây rất nhẹ nhàng, không dùng thêm workaround nào và không thấy vướng mắc.                                                     |
| **3 *(Câu hỏi "đáng sợ")*** | **Nguyên nhân thật đằng sau những tấm ảnh bị bỏ quên (**`Pain A` **vs.** `Pain B`**):** Việc không xử lý ảnh chụp là do *quên bẵng/bị chìm gây trễ việc thật*, hay do *chủ động lười với việc nhỏ còn việc lớn đã có nhóm Zalo nhắc*? | Chuyện thực tế đã xảy ra với các tấm ảnh chụp định "làm sau" nhưng chưa đụng tới trong tuần qua, và hậu quả thực sự (trễ hạn/cuống cuồng phút chót hay không sao cả).                     | Việc quan trọng user luôn tự nhớ hoặc được bạn bè trên Zalo nhắc kịp; ảnh bỏ xó chỉ là việc vặt họ chủ động bỏ qua, hoặc mở ảnh ra vẫn thiếu link/ngữ cảnh nên không dùng được. |

---

### 3.2. Kịch bản phỏng vấn của nhóm

- **Tiêu chí tuyển người:**
  > Chúng tôi cần nói chuyện với người đã **chụp màn hình điện thoại để lưu lại một thông tin và sau đó cần mở ra xem hoặc dùng lại** trong vòng **7** ngày gần đây.
- **Recruitment check** *(chỉ dùng để lọc đúng người, không tính là evidence chính)*:
  > `"Trong 7 ngày vừa qua, bạn có lần nào chụp màn hình điện thoại để giữ lại một thông tin gì đó rồi sau đấy cần mở ra dùng lại không?"`
- **Lời mở đầu & Xin phép ghi âm** *(không nhắc tới tính năng/AI, không xin feedback giải pháp)*:
  > `"Chào bạn, nhóm mình đang tìm hiểu xem mọi người trong lớp thường lưu nhanh và xem lại thông tin hàng ngày trên điện thoại như thế nào. Cuộc trò chuyện khoảng 15 phút thôi, không có câu trả lời đúng hay sai, mình chỉ muốn nghe câu chuyện thực tế của bạn. Để mình tập trung nghe mà không bị ghi sót ý, bạn cho mình xin phép ghi âm lại nhé? Bản ghi chỉ dùng để nghe lại làm bài tập và nộp cho giảng viên/TA, tuyệt đối không chia sẻ ra ngoài."`
- **Story opener (Neo vào lần gần nhất):**
  > `"Kể mình nghe về lần gần đây nhất trong tuần vừa rồi mà bạn chụp màn hình điện thoại để lưu lại một thông tin định dùng sau nhé — lúc đó tình huống bắt đầu như thế nào?"`
  > *(Gợi ý tự nhiên nếu bạn ấy chưa nhớ ngay: "Nếu tiện, bạn cứ tự mở mục Ảnh chụp màn hình trên máy của bạn lướt nhìn lại cho dễ nhớ cũng được nhé, không cần đưa màn hình cho mình xem đâu!")*
- **Big 3 Questions (Dùng làm xương sống, ưu tiên bám theo mạch chuyện của user):**

| Điều cần học                                                 | Câu hỏi sẽ dùng                                                                                                                                                                                                                                                                                                                                                             |
| :----------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Bối cảnh lưu tạm & Bản chất thông tin ($t_1$)**         | `"Quay lại đúng lúc bạn bấm chụp tấm ảnh đó — lúc ấy bạn đang ở đâu, đang bận việc gì và vì sao lúc đó bạn chọn chụp màn hình thay vì xử lý luôn hoặc ghi vào chỗ khác?"`                                                                                                                                                                                                   |
| **2. Hành trình tìm lại & Workaround ($t_2$)**               | `"Sau khi chụp tấm ảnh đó xong rồi cất máy đi, chuyện gì đã xảy ra tiếp theo với việc đó? Đến lúc cần dùng lại thông tin ấy thì bạn đã làm từng bước như thế nào?"` *(Nếu chưa rõ workaround, hỏi bồi:* `"Ngoài việc để ảnh nằm trong thư viện ra, bạn có làm thêm thao tác gì khác để giữ hoặc nhớ thông tin đó không?"`*)*                                                |
| **3. Câu hỏi "đáng sợ" — Phân xử** `Pain A` **vs.** `Pain B` | `"Nhìn lại các ảnh chụp màn hình trong khoảng 1 tuần qua của bạn, có tấm nào lúc chụp bạn định để làm một việc gì đó mà tới giờ vẫn chưa đụng tới hoặc xử lý muộn không? Kể mình nghe chuyện gì đã xảy ra với tấm ảnh đó nhé?"` *(Nếu họ nói việc quan trọng nào cũng nhớ làm kịp hết, hỏi đào sâu:* `"Làm thế nào mà bạn nhớ để xử lý kịp việc đó mà không bị lỡ vậy?"`*)* |

- **Probe bank — Chỉ dùng khi cần đào sâu câu chuyện:**
  - *"Lúc đó chuyện gì xảy ra tiếp theo?"*
  - *"Cụ thể lúc đó bạn đã làm gì từng bước?"*
  - *"Vì sao lúc đó bạn lại chọn cách đấy?"*
  - *"Khâu nào trong quá trình đó làm bạn tốn thời gian hoặc khó chịu nhất?"*
  - *"Trước đó bạn đã thử cách nào khác chưa?"*
  - *"Chuyện đó sau cùng kéo theo kết quả hay hậu quả gì?"*
  - *"Lần gần nhất trước lần đó nữa là khi nào? Có diễn ra giống vậy không?"*
- **Ba phản xạ khi dữ liệu bắt đầu lệch:**

| Khi user đưa ra... | Phản xạ | Câu nói cụ thể để kéo lại về Evidence |
| :--- | :---: | :--- |
| **Lời khen / xã giao** | **Deflect** | *"Cảm ơn bạn nhé. Quay lại lúc nãy bạn kể một chút — ngay thời điểm đó bạn đã xử lý tiếp thế nào?"* |
| **Câu trả lời chung chung ("thường thì...", "luôn luôn...") hoặc hứa hẹn tương lai** | **Anchor** | *"Để mình dễ hình dung hơn, bạn kể giúp mình đúng cái lần gần đây nhất chuyện đó xảy ra là hôm nào và diễn ra ra sao nhé?"* |
| **Ý tưởng hoặc yêu cầu tính năng ("giá mà có app/AI làm X...")** | **Dig** | *"Nghe thú vị đấy — nếu có cái đó thì nó giải quyết khâu nào đang làm khó bạn nhất? Hiện tại khi chưa có nó thì bạn đang xoay xở kiểu gì?"* |

---

## 4. Insight Summary (Chặng 4 — Tổng hợp từ 3 cuộc phỏng vấn)

### 4.1. Bảng gom Insight từ 3 thành viên

| Thành viên                          | Người dùng đã nói hoặc làm gì? *(nguyên văn câu nói hoặc hành vi đã xảy ra)*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Nhóm hiểu điều đó nghĩa là gì? *(diễn giải của nhóm)*                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Với giả thuyết của nhóm: `ủng hộ` / `bác bỏ` / `chưa rõ`                                              |
| :---------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------: |
| **Đào Ngọc Hân** (`2A202603779`)    | `P01` mở mục ảnh chụp màn hình 14 ngày qua chỉ có ảnh đôi giày tìm Shopee, ảnh tài khoản/mật khẩu web và bài dài trên Threads để đọc sau (không có ảnh lịch/deadline). Tìm lại ảnh chỉ *"mất mấy giây thôi, vuốt vuốt xuống vài cái thôi"*, không dùng workaround phụ (*"đọc xong là xoá luôn"*). Với ảnh chưa đọc: *"Cũng nhớ là mình chụp, còn có những cái kiểu không có thời gian thì cũng chẳng mở ra đọc"* và *"có dùng đến hay không thì nó cũng không ảnh hưởng mấy, bởi vì mấy cái đấy thường thường là mấy cái giải trí thôi ấy"*. Hồi còn đi học trên trường, nếu tìm ảnh không thấy nhanh thì *"đi nhắn tin hỏi"* nhóm.                                                                       | Với người dùng hiện không vướng lịch học dày trên trường, ảnh chụp màn hình chủ yếu là lưu mật khẩu tĩnh hoặc nội dung đọc tham khảo/giải trí không có hạn chót; việc không mở lại là do chủ động bỏ qua khi bận và không gây hậu quả thực tế (khớp với `Pain B`, làm yếu `Pain A`).                                                                                                                                                                                                                      | **Bác bỏ / Làm yếu** `Pain A` *(ủng hộ góc nhìn cạnh tranh* `Pain B`*)*                               |
| **Vũ Quốc Đạt** (`2A202603515`)     | `P02` (người đi làm) kể lần gần nhất trong tuần: chị quản lý gửi tệp công việc lúc đang vội nên chụp màn hình để về làm, *"Nhưng mà lúc về xong mình quên vào mất"* (`[01:17]`), đến tối chị quản lý nhắc mới nhớ mở ra làm. Tuy nhiên nói chung `P02` cho biết: *"Ít khi quên lắm. Bởi vì hầu như là công việc là trong ngày luôn mà. Mình sẽ dùng luôn"* (`[03:26]`); tìm lại ảnh chỉ mất *"thường là một giây thôi"* (`[02:10]`) vì *"cũng không nhiều ảnh lắm để mình tìm"* (`[03:52]`), không cần đặt nhắc riêng cho ảnh (`[02:28]`), ảnh trôi *"Chẳng có gì ra cả... chỉ là nó bị trôi đi một chút thôi"* (`[03:45]`), và với việc công việc đã dùng nhắc giờ trên app chat (*"Đến giờ nó sẽ kêu"*, `[04:45–05:04]`). *(Đã loại bỏ các câu đáp bị dẫn dắt ở `[01:54]`, `[02:15]`, `[03:33]`, `[03:54–04:10]`)*. | Có một bằng chứng thực tế ủng hộ nửa đầu của `Pain A` (chụp vội công việc lúc bận rồi về nhà bị quên), nhưng trường hợp đó đã được người quản lý nhắc kịp; đồng thời bác bỏ nửa sau của `Pain A` (không hề khó lục tìm ảnh — chỉ mất 1 giây) và củng cố `Pain B` vì việc công việc quan trọng đã có kênh nhắc riêng trong app chat. | **Chưa rõ / Bác bỏ một phần `Pain A`** *(ủng hộ ca quên khi đổi bối cảnh về nhà; bác bỏ ý khó tìm ảnh & ủng hộ `Pain B`)* |
| **Trần Trung Kiên** (`2A202604014`) | `P03` mở thư viện ảnh cho thấy các ảnh chụp lưu dùng sau gồm: tỷ giá USD/VND khi nhờ bạn mua laptop, yêu cầu khách hàng trong nhóm chat dự án (~8 tin/ngày sợ trôi), minh chứng bài lý luận chính trị, và ảnh review đồ ăn TikTok *(chưa mở lại)*. Để nhắc việc quan trọng như lịch thi, `P03` không dùng ảnh chụp màn hình: *"Cái này tôi hay viết ra giấy, xong rồi dán lên màn hình máy tính, ví dụ thế"*. Với ảnh công việc dự án: *"Có, có nhắc nhưng đấy giống như là việc phải làm hơn... mình cần phải nhìn lại vào cái ảnh đấy để đánh giá là mình đã làm những gì rồi. Đấy, thì giống như là việc bắt buộc phải làm luôn là nhắc"*; các ảnh review đồ ăn chưa mở xem cũng không gây hậu quả gì. | `P03` tách biệt hoàn toàn kênh "nhắc deadline" (giấy dán màn hình) với "ảnh chụp màn hình" (chụp để lưu đối chiếu/làm minh chứng/chống trôi tin nhắn nhóm chat hoặc giải trí). Ảnh bị bỏ quên chưa mở đều thuộc nhóm không gấp/giải trí; còn việc công việc quan trọng tự có yếu tố bắt buộc bên ngoài (nghiệm thu dự án, thanh toán) kéo user quay lại mở ảnh chứ không cần nhắc giờ (khớp với `Pain B`, làm yếu `Pain A`, đồng thời mở thêm nhánh hành vi **chụp để đối chiếu & chống trôi tin nhắn**). | **Bác bỏ / Làm yếu** `Pain A` *(ủng hộ góc nhìn cạnh tranh* `Pain B`*; mở thêm nhánh chụp đối chiếu)* |

---

### 4.2. Đối chiếu nhanh với giả thuyết & Tóm tắt Insight

- **Điểm lặp lại ở từ 2 người trở lên** *(tình huống, hành vi hoặc cách xoay xở tạm)*:
  > 1. **Tìm lại ảnh trong thư viện rất nhanh, không phải điểm nghẽn chính (`2/3` người — `P01`, `P02`):** Cả `P01` (*"mất mấy giây thôi, vuốt vuốt xuống vài cái thôi"*) và `P02` (*"thường là một giây thôi"*) đều mở lại được ảnh ngay mà không gặp tình trạng chìm ảnh khó tìm.
  > 2. **Không trông chờ vào thư viện ảnh để nhắc việc quan trọng có hạn (`3/3` người — `P01`, `P02`, `P03`):** Người dùng dựa vào kênh nhắc riêng bên ngoài hoặc tác nhân xã hội — `P03` viết giấy note dán lên màn hình máy tính cho lịch thi/việc quan trọng và được yêu cầu nghiệm thu dự án kéo quay lại; `P02` dùng nhắc hẹn trong app chat (*"Đến giờ nó sẽ kêu"*) và có quản lý nhắc buổi tối; `P01` nếu cần gấp lúc đi học mà vuốt không thấy ngay thì nhắn tin hỏi nhóm.
  > 3. **Ảnh chụp để "xem/làm sau" nhưng bỏ quên chưa mở phần lớn thuộc nhóm giải trí hoặc ưu tiên thấp, không gây hậu quả đáng kể (`2/3` người — `P01`, `P03`, và thói quen chung của `P02`):** `P01` để tồn các bài đọc Threads giải trí, `P03` để tồn ảnh review đồ ăn TikTok, còn `P02` nhận xét chung *"Chẳng có gì ra cả... chỉ là nó bị trôi đi một chút thôi"*.
- **Đối chiếu `Pain A` vs. `Pain B`:**
  > - **`Pain A` bị làm yếu rõ rệt:** Chưa có bằng chứng nào cho thấy người dùng bị chìm ảnh khó tìm dẫn tới trễ hạn nghiêm trọng chỉ vì thiếu công cụ nhắc trong thư viện ảnh. Chỉ có duy nhất một tình huống cục bộ ở `P02` ủng hộ nửa đầu của `Pain A` (*"lúc về xong mình quên vào mất"* khi chụp tệp công việc rồi rời chỗ làm về nhà), nhưng vẫn được quản lý nhắc kịp buổi tối và tự tìm lại ảnh trong 1 giây.
  > - **`Pain B` (giả thuyết cạnh tranh) có bằng chứng ủng hộ mạnh ở cả `3/3` cuộc phỏng vấn:** Việc quan trọng có hạn vốn đã được xử lý ngay trong ngày (`P02`), có kênh nhắc riêng ngoài thư viện ảnh (`P02`, `P03`) hoặc được người liên quan nhắc lại (`P01`, `P02`, `P03`); những ảnh nằm im chưa đụng tới chủ yếu là nội dung giải trí/tham khảo không gây thiệt hại thực tế.
- **Chi tiết bất ngờ nằm ngoài dự đoán ban đầu:**
  > 1. **Ý định chụp màn hình trong thực tế rộng hơn bài toán "nhắc deadline":** Ngoài lưu để đọc sau, người dùng chụp màn hình chủ yếu để **làm bằng chứng đối chiếu & chống trôi tin nhắn nhóm chat công việc** (`P03`: tỷ giá USD/VND mua laptop, bill chuyển khoản, minh chứng bài làm, ~8 yêu cầu khách hàng/ngày trong nhóm chat), **tìm kiếm mua sắm** (`P01`: chụp đôi giày tìm Shopee), hoặc **lưu lâu dài thông tin tĩnh** (`P01`: tài khoản/mật khẩu web).
  > 2. **Độ lệch tuyển chọn Actor & khung thời gian:** Khung 7 ngày quá hẹp nên nhóm phải nới lên 14 ngày (`P01`, `P03`), đồng thời 2/3 người phỏng vấn hôm nay không nằm đúng bối cảnh học viên đang chạy nhiều lịch thi/deadline dày trên trường (`P01` hiện không học chính khóa, `P02` là người đi làm xử lý việc ngay trong ngày).

#### Các Insight cốt lõi của nhóm *(kèm bằng chứng nguyên văn từ bảng 4.1)*

1. **Insight 1:** Người dùng tách biệt kênh nhắc việc quan trọng có hạn ra khỏi thư viện ảnh và dựa vào công cụ bên ngoài hoặc người liên quan nhắc lại, thay vì kỳ vọng ảnh chụp màn hình sẽ nhắc giúp họ. — *Bằng chứng:* `P03` nói về lịch thi: *"Cái này tôi hay viết ra giấy, xong rồi dán lên màn hình máy tính, ví dụ thế"*; `P02` dùng nhắc hẹn trong app chat cho việc công ty (*"Đến giờ nó sẽ kêu"*) và được quản lý nhắc tối; `P01` *"nếu mà vuốt mãi không thấy thì đi nhắn tin hỏi"* nhóm.
2. **Insight 2:** Những tấm ảnh chụp màn hình bị bỏ quên chưa mở lại phần lớn là nội dung giải trí hoặc tham khảo ưu tiên thấp không gây hậu quả thực tế, và thao tác lục tìm ảnh cũng không phải rào cản lớn như giả định ban đầu. — *Bằng chứng:* `P01` nói về các bài Threads chưa đọc: *"Có dùng đến hay không thì nó cũng không ảnh hưởng mấy, bởi vì mấy cái đấy thường thường là mấy cái giải trí thôi ấy"* và tìm ảnh *"mất mấy giây thôi, vuốt vuốt xuống vài cái thôi"*; `P03` chỉ còn *"mấy cái tôi bảo là chụp đồ ăn ấy, chụp review đồ ăn chưa mở ra"*; `P02` tìm ảnh *"thường là một giây thôi"* và nói *"Chẳng có gì ra cả... chỉ là nó bị trôi đi một chút thôi"*.
3. **Insight 3:** Hành vi chụp màn hình thực tế thiên mạnh về **lưu bằng chứng đối chiếu, chống trôi tin nhắn và lưu thông tin tĩnh** hơn là tạo danh sách việc có hạn chót, dù nguy cơ quên cục bộ vẫn có thể xảy ra khi người dùng chuyển bối cảnh từ lúc bận sang về nhà. — *Bằng chứng:* `P03` chụp tỷ giá USD/VND và chụp yêu cầu khách hàng vì *"đây là nhóm chung nên mọi người nhắn rất nhiều và sẽ bị trôi tin nhắn"*; `P01` giữ lại ảnh tài khoản/mật khẩu web để đối chiếu dài hạn; trong khi `P02` gặp đúng một lần quên khi rời chỗ làm về nhà (*"Nhưng mà lúc về xong mình quên vào mất"*).

#### Kết luận bước đầu về Giả thuyết & Ẩn số còn lại

- **Trạng thái giả thuyết của nhóm (`được ủng hộ` / `bị bác bỏ` / `chưa đủ bằng chứng` — *chưa kết luận validated*):**
  > **Bị bác bỏ một phần / Chưa đủ bằng chứng ủng hộ `Pain A` *(nghiêng mạnh về giả thuyết cạnh tranh `Pain B` — chưa kết luận validated)*** — Qua 3 cuộc phỏng vấn đầu tiên, rào cản *"ảnh bị chìm khó tìm dẫn tới quên deadline gây hậu quả lớn"* chưa xuất hiện rõ; người dùng đã có kênh nhắc riêng cho việc quan trọng, còn các ảnh bị bỏ quên hầu hết là nội dung giải trí không gây thiệt hại.
- **Ẩn số còn lại *(điều vẫn chỉ là giả định, cần hỏi thêm hoặc thử bằng Prototype ở Ngày 19)*:**
  > 1. **Chưa kiểm chứng đủ đúng phân khúc Actor mục tiêu:** Vì `P01` hiện không còn học trên trường và `P02` là người đi làm xử lý việc ngay trong ngày, nhóm chưa rõ ở đúng nhóm **học viên đang học cao điểm nhiều lịch thi/deadline nhóm trong khung 14–30 ngày**, tần suất quên việc khi chuyển bối cảnh (như ca *"về nhà quên mất"* của `P02`) có đủ thường xuyên và đủ đau hay không.
  > 2. **Nhu cầu tiềm năng ở nhánh hành vi mới phát hiện:** Với nhóm người dùng hay chụp màn hình để **chống trôi tin nhắn yêu cầu công việc hoặc lưu minh chứng/tài khoản đối chiếu** (`P01`, `P03`), việc gom và tìm lại ảnh theo ngữ cảnh công việc có tạo ra giá trị thật hay thao tác vuốt thư viện hiện tại đã đủ nhanh?
  > 3. **Hành vi thực tế khi gặp gợi ý/thông báo (kiểm thử ở Ngày 19):** Nếu có tính năng gợi ý lưu nhắc ở thời điểm chụp vội ($t_1$) hoặc nhắc lại cuối ngày khi về nhà ($t_2$), người dùng có thực sự tương tác hay sẽ bỏ qua theo quán tính vì đa số ảnh chụp là ảnh dùng ngay/giải trí?

---

## 5. Reflection cá nhân (Chặng 4)

### 5.1. Đào Ngọc Hân — `2A202603779`

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   > Qua cuộc trò chuyện với Khiêm (`P01`), mình nhận ra ảnh chụp màn hình của người dùng mang nhiều ý định đa dạng hơn nhiều so với suy nghĩ ban đầu của mình và nhóm. Trước khi phỏng vấn, mình chỉ tập trung vào một vài use case hẹp như lưu lịch thi hay deadline có giờ cố định, trong khi thực tế người dùng còn chụp màn hình để tìm sản phẩm trên Shopee, lưu lâu dài tài khoản/mật khẩu web, hoặc lưu bài viết dài trên Threads để lúc rảnh đọc giải trí — những trường hợp vốn không có hạn chót gấp gáp như giả thuyết `Pain A` đặt ra.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   > Việc gợi ý bạn mở trực tiếp mục Ảnh chụp màn hình trên điện thoại để nhìn lại (`[00:17]`) và nới mốc thời gian ra 2 tuần (`[01:31]`) đã giúp bạn chỉ ra được đúng các tấm ảnh thật (đôi giày, mật khẩu web, bài Threads). Tuy nhiên, khi nghe lại băng mình thấy mình còn nói và giải thích ví dụ hơi dài, có đoạn mớm sẵn lý do trong câu hỏi (như lúc lấy ví dụ lịch thi thay đổi ở `[05:29–05:41]`) khiến người được phỏng vấn chỉ trả lời ngắn rồi gật đầu theo thay vì tự kể sâu câu chuyện của họ, đồng thời mình chưa đào thật kỹ vào từng use case khác ngoài việc học.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   > Nếu phỏng vấn lại, mình sẽ mở rộng phạm vi nhìn lại ảnh chụp màn hình lên khoảng **14–15 ngày** ngay từ đầu thay vì bó hẹp 7 ngày (đồng thời lọc rõ hơn bối cảnh công việc/học tập hiện tại của người được hỏi), và điều chỉnh cách hỏi theo hướng **mình hỏi ngắn gọn hơn, nói ít lại để nhường không gian cho người dùng tự kể sâu hơn** về từng tình huống thực tế của họ.

---

### 5.2. Vũ Quốc Đạt — `2A202603515`

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   > Qua cuộc trò chuyện với Việt Anh, mình có thêm một bằng chứng thực tế cho nửa (a) của Pain A: người dùng có thể chụp một nội dung cần xử lý sau rồi quên mất việc đó. Việt Anh kể rằng sau khi chụp tệp chị quản lý gửi, "về xong mình quên mất", đến tối chị nhắc mới nhớ [01:12–01:21]. Tuy nhiên, trường hợp này được cứu bởi lời nhắc từ người khác nên chưa thể khẳng định ảnh chụp là nguyên nhân khiến người dùng quên. Ngược lại, nửa (b) của Pain A là ảnh bị chìm và khó tìm lại chưa xuất hiện ở Việt Anh bạn nói thường tìm ảnh chỉ mất "một giây" [02:10] và cũng không có quá nhiều ảnh để tìm [03:52]. Ngoài ra, Việt Anh đã có cách đặt nhắc riêng cho công việc trong app chat [04:45–05:04], cho thấy nhu cầu nhắc việc có thể đã có workaround bên ngoài thư viện ảnh. Việt Anhcũng là người đi làm thay vì học viên, nên đây là dữ liệu từ một actor khác với nhóm người dùng mục tiêu. Vì chỉ phỏng vấn một người nên những điểm này chưa đủ để kết luận cho toàn bộ người dùng.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   > Câu hỏi "kể lần gần nhất trong tuần" [00:54] đã giúp Việt Anh kể lại một tình huống cụ thể, từ lúc chụp tệp chị quản lý gửi đến khi được nhắc lại vào buổi tối [01:04–01:26]. Câu hỏi "vì sao chụp thay vì lưu cách khác" [01:33] cũng giúp mình biết lúc đó bạn đang vội nên chọn cách chụp nhanh. Câu hỏi về cách xử lý để không bị lỡ việc [04:20] tuy có gợi ý trước, nhưng vẫn giúp phát hiện một workaround thực tế là Việt Anh đặt nhắc trong app chat [04:45–05:04]. Tuy nhiên, một số câu hỏi như [01:54], [02:15], [03:33] và [03:54–04:10] đã đưa sẵn kết luận hoặc đáp án, nên Việt Anh chủ yếu trả lời "Đúng rồi / Ừ" thay vì tự kể. Đặc biệt, ở [03:45] Việt Anh tự nói "Chẳng có gì ra cả", nhưng sau đó mình lại đưa ra gợi ý "mất thông tin, mất thời gian" và nhận được sự đồng ý. Đây là tín hiệu cần ưu tiên câu trả lời tự phát của người dùng hơn là câu trả lời sau khi interviewer đã gợi ý.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   > Nếu phỏng vấn lại, mình sẽ ưu tiên hỏi người dùng đúng với actor mà nhóm đã chọn là học viên, thay vì chỉ tiếp tục với người đi làm. Khi hỏi, mình sẽ tập trung vào các tình huống cụ thể trong quá khứ và hỏi ngắn hơn, tránh đưa sẵn kết luận cho người dùng. Ví dụ, mình sẽ hỏi: "Lúc bạn bấm chụp cái tệp chị gửi, lúc đó bạn đang ở đâu, đang làm gì?", "Tối hôm đó chị nhắc bạn như thế nào, rồi bạn làm gì ngay sau đó?", "Việc đó cuối cùng có bị muộn không, ai bị ảnh hưởng?". Với workaround, mình sẽ hỏi rõ hơn: "Lần gần nhất bạn đặt nhắc trong app chat là khi nào, cho việc gì, và lần này vì sao không đặt?". Đồng thời, nếu người dùng nhắc đến những chi tiết chưa rõ như "giá lô", "để trong bài" [04:47–04:54], mình sẽ hỏi tiếp đó là app nào, dùng để làm gì và được thiết lập như thế nào thay vì bỏ qua tín hiệu.

---

### 5.3. Trần Trung Kiên — `2A202604014`

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**
   > Phần lớn ảnh chụp màn hình được người dùng (`P03`) sử dụng trong các trường hợp làm minh chứng đối chiếu, dùng ngay tức thời, hoặc thuộc nhóm tự nguyện, không bắt buộc, không quá quan trọng và không có thời hạn (như lưu quán ăn để rảnh mới đi). Còn những việc quan trọng có thời hạn thường được áp dụng các phương pháp gợi nhớ khác mang tính lặp lại cao và dễ bắt gặp hơn — như trường hợp của `P03` là viết ra giấy note rồi dán lên màn hình máy tính (`[08:24]`), thay vì dựa vào thư viện ảnh.
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**
   > Việc neo vào một thời điểm cụ thể như hỏi về *"lần gần nhất"* (`[00:10]`), làm rõ đặc điểm tình huống cần tìm (ảnh chụp màn hình lưu lại để một thời gian sau mới cần dùng chứ không phải ảnh chụp gửi đi ngay như bill chuyển khoản ở `[03:28]`), và đưa ra ví dụ tương tự (như chụp lại slide hồi còn đi học ở `[03:28]`) đã giúp người được phỏng vấn mở điện thoại rà lại và kể được các tình huống đúng trọng tâm hơn.
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**
   > Nếu phỏng vấn lại, mình sẽ lọc rõ yêu cầu đối với tình huống ngay từ đầu (chỉ rõ tiêu chí ảnh lưu để dùng sau) thay vì để người dùng nhớ ra một tình huống chưa thật sự phù hợp rồi mới phải giải thích và chỉnh hướng lại giữa chừng. Mặt khác, việc giới hạn chặt khoảng thời gian trong 7 ngày gần nhất cũng thu hẹp số tình huống người được phỏng vấn có thể đưa ra, nên mình sẽ nới khung thời gian rộng hơn ngay từ câu mở đầu.

---

## 6. AI Support Log

> Khai báo minh bạch cách sử dụng AI của các thành viên trong bài lab. Không sử dụng AI để tạo dữ liệu phỏng vấn giả, bịa quote, tóm tắt làm sai lệch transcript, suy diễn chi tiết user chưa nói hoặc viết thay *Reflection*.

| Giai đoạn                                                                 | Ai dùng                                                              | Công cụ AI & Cách sử dụng                                                                                                                                                                                                                                                                                                    | Điểm AI gợi ý sai / chung chung / hời hợt (nếu có)                                                                                                                                                       | Cách nhóm tự kiểm tra và chỉnh sửa                                                                                                                                                          |
| :------------------------------------------------------------------------ | :------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Chuẩn bị khung Repo & Đề bài Làn mở**                                   | Đào Ngọc Hân (`2A202603779`)                                         | Dùng **Antigravity (Gemini)** dựng cấu trúc file repo nhóm (`TEAM.md`, `README.md`, bộ file `interview/` cho 3 thành viên) và chuẩn hoá câu chữ mục *Solution Directive* Làn mở đúng mẫu 6 case gốc.                                                                                                                         | Bản nháp gợi ý đầu tiên còn có từ ngữ hơi nghiêng về mục đích (*"để lưu tạm việc cần nhớ"*), dễ chạm ranh giới nêu trước JTBD.                                                                           | Gọt bỏ các từ chỉ mục đích/kết quả trong phần mô tả tính năng, chỉ giữ đúng luồng cơ chế `Trigger → Input → AI action → Output → User control`.                                             |
| **Chặng 1 — Đặt giả thuyết**                                              | Đào Ngọc Hân (`2A202603779`) *(tổng hợp từ nháp của Hân, Đạt, Kiên)* | Sau khi 3 thành viên tự viết suy luận cá nhân, Đào Ngọc Hân dùng **Antigravity (Gemini)** hỏi phản biện *Socratic & First Principles* để tổng hợp và rà lỗi **Gate 1** (*solution ngụy trang thành pain*).                                                                                                                   | AI có xu hướng gom chung các kiểu ảnh chụp màn hình nếu nhóm không tự chỉ ra sự khác biệt thực tế giữa *ảnh lịch thi có hạn* (Hân, Đạt) và *ảnh slide bài giảng không có hạn* (Kiên).                    | Dùng chính sự đối lập thực tế giữa 3 thành viên để tách rõ *Actor* và *Pain A vs. B*, đồng thời tự loại bỏ các cụm dính giải pháp (*"muốn lên lịch nhắc"*, *"không có tính năng gợi nhớ"*). |
| **Chặng 2 — Conversation Guide**                                          | Đào Ngọc Hân (`2A202603779`)                                         | Dùng **Antigravity (Gemini)** gợi ý cấu trúc câu hỏi mở bám theo *Big 3* và kiểm tra các bẫy dẫn dắt theo *The Mom Test*.                                                                                                                                                                                                    | Câu hỏi do AI nháp mang âm hưởng văn viết, hơi dài nếu đọc nguyên văn trên lớp (dễ vướng lỗi đọc kịch bản máy móc ở Gate 3).                                                                             | Chỉ giữ ý xương sống và chuyển sang khẩu ngữ tự nhiên khi hỏi trực tiếp bạn ngoài nhóm.                                                                                                     |
| **Chặng 3 & 4 — Gỡ băng (STT), Lọc Facts & Biên tập diễn đạt Reflection** | Đào Ngọc Hân (`2A202603779`)                                         | Dùng **Antigravity (Gemini)** chuyển giọng nói thành chữ nguyên văn (Speech-to-Text) từ file ghi âm `09:00` sang `2A202603779-transcript.md` (che SĐT cá nhân để bảo mật), trích lọc đúng Facts vào `2A202603779-notes.md`, và chỉnh câu chữ mượt hơn từ ý nháp *Reflection* do chính Đào Ngọc Hân tự đúc kết sau phỏng vấn. | Nếu không lọc kỹ, rất dễ gom luôn câu trả lời *"Ừ, cũng có thể là vì cái lý do đấy đấy"* ở mốc `[05:42]` vào làm bằng chứng, trong khi thực tế đó là câu trả lời hùa theo câu hỏi gợi ý của interviewer. | Kiểm tra đối chiếu lại với file ghi âm gốc, loại bỏ câu trả lời bị dẫn dắt ở `[05:42]` khỏi nhóm bằng chứng độc lập, và cá nhân tự nêu ý nhận xét sau phỏng vấn trước khi biên tập câu chữ. |
| **Chặng 3 & 4 — Gỡ băng, Lọc Facts, Bảng Insight & Biên tập Reflection**  | Trần Trung Kiên (`2A202604014`)                                      | Dùng **Antigravity (Gemini)** chuyển giọng nói thành chữ và làm sạch từ đệm từ file ghi âm `12:34` sang `2A202604014-transcript.md`, trích lọc *facts* sang `2A202604014-notes.md`, chuẩn hoá bảng 4.1 và chỉnh chính tả/câu chữ cho 3 ý *Reflection* do chính Trần Trung Kiên tự viết.                                      | AI lược bớt phần trao đổi đầu/cuối khi làm sạch transcript và cần kiểm tra lại đối với các đoạn nhỏ không rõ tiếng (`[06:23]`).                                                                          | Tự nghe đối chiếu lại bản ghi âm gốc, giữ ranh giới *facts* và *diễn giải* ở bảng 4.1, và tự đúc kết nội dung 3 câu *Reflection* ở Mục 5.3 trước khi nhờ biên tập câu chữ.                  |
| **Chặng 3 & 4 — Gỡ băng, Lọc Facts, Bảng Insight & Biên tập Reflection**  | Vũ Quốc Đạt (`2A202603515`)                                          | Dùng **turboscribe** để gỡ băng file 5 phút 15 giây. Claude dùng để định dạng transcript, rút facts vào `2A202603515-notes.md`                                                                                                                                                                                               | Bản gỡ băng tự động nghe sai/đứt câu ("giá lô", "bù phát", "buộn"); gán người nói có chỗ chưa chắc.                                                                                                      | Nghe lại bản ghi, sửa từ sai, gán lại người nói, kiểm tra facts với file gốc. Reflection do Đạt tự viết sau khi nghe lại.                                                                   |
| **Chặng 4 — Tổng hợp Mục 4.1 (Đạt) & 4.2 Insight Summary**                | Đào Ngọc Hân (`2A202603779`)                                         | Dùng **Antigravity (Gemini)** đối chiếu dữ liệu từ 3 file `interview/*-notes.md` và `*-transcript.md` của 3 thành viên để điền nốt dòng của Đạt ở bảng `4.1` và tổng hợp 3 Insight kèm trích dẫn nguyên văn, đối chiếu `Pain A vs. Pain B` và ẩn số còn lại ở mục `4.2`.                                                      | Cần tránh gom cả các câu trả lời bị dẫn dắt từ lượt phỏng vấn của Hân (`[05:42]`) và Đạt (`[01:54]`, `[03:54–04:10]`) vào bằng chứng chính, cũng như không được kết luận vội là đã kiểm chứng xong.     | Chỉ trích dẫn nguyên văn các câu trả lời tự phát đã kiểm chứng trong 3 file `notes.md`, tách rõ phần bị bác bỏ/làm yếu của `Pain A` với phần ủng hộ `Pain B` và giữ đúng trạng thái *chưa validated*. |

---

## Checklist tự kiểm tra trước khi nộp Repo nhóm

- [x] Repo nhóm đặt đúng tên: `K5-Track1-Day17-3Gigawatts` (và **cả 3 thành viên** đều dán link repo nhóm này vào bài Lab Submission trước `23:59 ngày 01/12`)
- [x] `TEAM.md` có đủ họ tên và mã học viên của cả 3 thành viên
- [x] `README.md` có đầy đủ **6 phần** bắt buộc
- [x] Đủ 3 file `interview/MãHọcViên-notes.md` của chính lượt từng thành viên làm interviewer
- [x] Đủ 3 bản ghi âm (hoặc `*-recording-link.md` mở quyền xem cho GV/TA, **không** để công khai tự do) và người được phỏng vấn đã đồng ý ghi âm
- [x] Đủ 3 file `interview/MãHọcViên-transcript.md` (hoặc `.txt`) giữ nguyên lời hai bên đi kèm mỗi bản ghi
- [x] `Insight Summary` có bằng chứng nguyên văn và ghi rõ giả thuyết `được ủng hộ / bị bác bỏ / chưa đủ bằng chứng` (không tuyên bố *validated*)
- [x] `Reflection` có đủ phần riêng của cả 3 thành viên kèm họ tên và mã học viên
