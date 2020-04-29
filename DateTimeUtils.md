## 日期和时间工具类（DateTimeUtils）

### 将时间格式化成字符串

format(Date date, String pattern)

format(LocalDateTime dateTime, String pattern)

format(Long timestamp, String pattern)

format(Instant instant, String pattern)

### 字符串格式的日期时间解析成日期时间格式

parseLocalDateTime(String dateTimeStr, String pattern)

parseInstant(String source, String pattern)

parseDate(String source, String pattern)

### 转换成时间戳（毫秒数）

toMillisecond(Date date)

toMillisecond(LocalDateTime localDateTime)

### 转换成时间戳（秒数）

toSecond(LocalDateTime localDateTime)

### 将 Instant 转换成 LocalDateTime

toLocalDateTime(Instant instant)

### 将 Date 转换成 Instant

toInstant(Date date)

### 将 Date 转换成 LocalDateTime

toLocalDateTime(Date date)

### 比较两个时间大小，简言之，{@code before < after} 是否成立

isBefore(LocalDateTime before, LocalDateTime after)

### 时间戳（毫秒）转为 LocalDateTime

toLocalDateTime(Long timestamp)