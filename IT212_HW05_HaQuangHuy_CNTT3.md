1. Ý đồ thiết kế quy trình 2 bước (Generator & Auditor)
Việc sử dụng một quy trình 2 bước (Sinh mã nguồn và Kiểm chứng độc lập) giải quyết được nhược điểm "điểm mù tự tin" của AI.

Khi ở vai trò Generator (Người tạo), AI thường cố gắng thoả mãn các yêu cầu chính (Happy Path) càng nhanh càng tốt, dễ dẫn đến việc bỏ sót các trường hợp ngoại lệ (Edge Cases) hoặc sử dụng các thư viện cũ không tối ưu.

Việc thiết lập một prompt thứ hai đóng vai trò Auditor (Kiểm duyệt viên) giúp tách biệt môi trường tư duy, ép AI chuyển sang trạng thái "tìm lỗi" (Zero-Trust). Lúc này, AI sẽ sử dụng tư duy phản biện để đánh giá lại chính đoạn code vừa sinh ra, tập trung vào bảo mật, tính an toàn luồng (thread-safety), và xử lý thời gian thực tế (múi giờ, năm nhuận, định dạng ngày tháng) trước khi chốt phương án cuối cùng.

2. Thiết kế Prompt
Bước 1: Prompt sinh mã nguồn (Code Generation)
"Đóng vai là một kỹ sư phần mềm Java, hãy viết một lớp TicketValidator để kiểm tra tính hợp lệ của mã vé xe khách (Ticket Code).

Quy tắc nghiệp vụ:

Mã vé bắt buộc phải tuân theo cấu trúc: Bắt đầu bằng BUS-, tiếp theo là 2 ký tự chữ in hoa đại diện cho tỉnh thành (ví dụ HN, SG), tiếp theo là dấu gạch ngang -, và kết thúc bằng 6 chữ số định dạng YYMMDD biểu diễn ngày đi xe. (Ví dụ: BUS-HN-260615).

Ràng buộc thời gian: Ngày đi xe trích xuất từ mã vé không được nằm trong quá khứ (phải lớn hơn hoặc bằng ngày hiện tại của hệ thống).

Yêu cầu xử lý ngoại lệ (Edge Cases):

Bắt lỗi mã vé null hoặc chuỗi rỗng.

Bắt lỗi định dạng ngày tháng không hợp lệ (ví dụ: ngày 32, tháng 13).

Vui lòng cung cấp mã nguồn Java để thực hiện tính năng này."

Bước 2: Prompt kiểm chứng độc lập (AI Auditing)
"Đóng vai là một Kỹ sư Kiểm thử phần mềm & Kiểm toán bảo mật chuyên nghiệp (Senior QA & Security Auditor). Hãy rà soát thật khắt khe đoạn mã nguồn Java vừa được sinh ra ở trên.

Mục tiêu đánh giá:

Phân tích chuỗi & Regex: Cách cắt chuỗi hoặc biểu thức chính quy đang dùng có dễ gặp lỗi StringIndexOutOfBoundsException hay từ chối sai mã vé hợp lệ nào không?

Xử lý thời gian (Date/Time): Thư viện ngày tháng đang dùng có rủi ro nào về Thread-safe (ví dụ: SimpleDateFormat), múi giờ (Timezone), hay khả năng "tự động sửa ngày" (lenient parsing - tự động đổi 32/01 thành 01/02) không? Có rủi ro khi chuyển giao năm mới (YY) không?

Hãy liệt kê chi tiết các lỗ hổng tìm thấy và đề xuất phương án tối ưu nhất sử dụng API hiện đại của java.time (ví dụ LocalDate). Sau đó, hãy viết lại mã nguồn Java hoàn chỉnh và tối ưu nhất."

3. Minh chứng thực tế (Log Hội thoại mô phỏng)
Dưới đây là nội dung tái hiện quá trình AI xử lý 2 prompt trên:

🔹 Kết quả Bước 1 (Mã nguồn sinh ra lần đầu)
Java
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.regex.Pattern;

public class TicketValidator {
    private static final String TICKET_PATTERN = "^BUS-[A-Z]{2}-\\d{6}$";
    private static final SimpleDateFormat DATE_FORMAT = new SimpleDateFormat("yyMMdd");

    public static boolean isValidTicket(String ticketCode) {
        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        if (!Pattern.matches(TICKET_PATTERN, ticketCode)) {
            return false;
        }

        String dateString = ticketCode.substring(7); // Cắt 6 số cuối
        try {
            Date travelDate = DATE_FORMAT.parse(dateString);
            Date currentDate = new Date();
            
            // Xóa thời gian (giờ, phút, giây) để so sánh chỉ ngày
            currentDate.setHours(0);
            currentDate.setMinutes(0);
            currentDate.setSeconds(0);

            return !travelDate.before(currentDate);
        } catch (ParseException e) {
            return false;
        }
    }
}
🔹 Kết quả Bước 2 (Phần AI tự kiểm duyệt chỉ ra lỗi)
Báo cáo Audit:

Lỗ hổng xử lý thời gian (SimpleDateFormat): * SimpleDateFormat không Thread-safe. Nếu ứng dụng là một Web Server có nhiều luồng (threads) cùng gọi biến static DATE_FORMAT, ứng dụng sẽ gặp lỗi crash hoặc sai số ngày tháng nghiêm trọng.

SimpleDateFormat mặc định là Lenient (dễ dãi). Nó sẽ tự động chuyển ngày không hợp lệ (ví dụ: ngày 32 tháng 12) thành ngày của tháng tiếp theo thay vì ném lỗi ParseException. Điều này vi phạm yêu cầu chặn định dạng ngày không hợp lệ.

Lỗi logic so sánh ngày: Các hàm setHours, setMinutes của Date đã bị Deprecated (lỗi thời) từ rất lâu. Việc loại bỏ giờ/phút theo cách này rất dễ bị sai lệch khi liên quan đến múi giờ của máy chủ.

Đề xuất sửa đổi:
Loại bỏ hoàn toàn java.util.Date và SimpleDateFormat. Chuyển sang sử dụng java.time.LocalDate và DateTimeFormatter của Java 8+ để giải quyết triệt để Thread-safe, cấu hình ResolverStyle.STRICT để chặn ngày giả mạo, và hỗ trợ nhận diện Múi giờ hệ thống mặc định.

🔹 Mã nguồn Java tối ưu cuối cùng (Sau khi Audit)
Java
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.format.ResolverStyle;
import java.util.regex.Pattern;

public class TicketValidator {

    // Regex đảm bảo cấu trúc: BUS- + 2 chữ hoa + - + 6 chữ số
    private static final Pattern TICKET_PATTERN = Pattern.compile("^BUS-[A-Z]{2}-\\d{6}$");
    
    // Sử dụng DateTimeFormatter hiện đại, Thread-safe và bật chế độ kiểm tra ngày tháng nghiêm ngặt (STRICT)
    private static final DateTimeFormatter DATE_FORMATTER = DateTimeFormatter
            .ofPattern("uuMMdd")
            .withResolverStyle(ResolverStyle.STRICT);

    public static boolean isValidTicket(String ticketCode) {
        // Bắt lỗi null hoặc rỗng
        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        // Bắt lỗi sai định dạng cấu trúc
        if (!TICKET_PATTERN.matcher(ticketCode).matches()) {
            return false;
        }

        // Cắt chuỗi lấy 6 ký tự ngày tháng
        String dateString = ticketCode.substring(7, 13); 

        try {
            // Parse ngày đi xe
            LocalDate travelDate = LocalDate.parse(dateString, DATE_FORMATTER);
            
            // Lấy ngày hiện tại tại múi giờ mặc định của hệ thống
            LocalDate currentDate = LocalDate.now(ZoneId.systemDefault());

            // Đảm bảo ngày đi không nằm trong quá khứ
            return !travelDate.isBefore(currentDate);

        } catch (DateTimeParseException e) {
            // Bắt lỗi nếu chuỗi ngày không có thật (ví dụ: ngày 32, tháng 13)
            return false;
        }
    }
}
