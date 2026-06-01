CSRF chủ yếu nguy hiểm với ứng dụng web dùng session + cookie. Khi người dùng đã đăng nhập, trình duyệt tự động gửi cookie phiên trong các request tiếp theo. Nếu người dùng bị dụ bấm vào trang độc hại, trang đó có thể gửi request thay người dùng đến hệ thống thật.

Với REST API cho mobile app dùng token trong header, ví dụ:

Authorization: Bearer <token>

client phải chủ động gắn token vào header. Trình duyệt không tự động gắn Authorization như cookie session, nên rủi ro CSRF thấp hơn nhiều.

Tuy nhiên, không nên tắt CSRF một cách mù quáng. Nếu ứng dụng vẫn dùng cookie/session cho web truyền thống mà tắt CSRF, kẻ tấn công có thể lợi dụng trình duyệt của người dùng để gửi request thay đổi dữ liệu như đổi mật khẩu, đặt hàng, chuyển tiền, xóa dữ liệu…

Spring Security hỗ trợ CSRF token qua cookie XSRF-TOKEN và header X-XSRF-TOKEN khi dùng CookieCsrfTokenRepository. Cách này phù hợp hơn với SPA/API có client đọc token và gửi lại trong header.