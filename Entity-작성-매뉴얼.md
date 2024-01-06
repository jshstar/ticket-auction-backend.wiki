1. Setter 사용 금지

2. 어노테이션 순서
   Lombok 어노테이션
   JPA 관련 어노테이션 

3. Lombok 
    - `@NoArgsConstructor(access = AccessLevel.PROTECTED)`
    - `@AllArgsConstructor(access = AccessLevel.PRIVATE)`

4. 모든 컬럼에 해당하는 필드에 `@Column` 어노테이션을 사용하여 명시하기 
5. `@Comment` 어노테이션을 사용하여 컬럼 disc 작성하기

6. 생성자
    - 기본 생성자 private 
    - 정적 팩토리 메소드를 활용하여 생성자 메소드 제공
        - 파라미터는 각 request객체를 인자를 받아 구현

예시
```
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@AllArgsConstructor(access = AccessLevel.PRIVATE)
@Table(name = "auction")
@Entity
public class Auction {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;

	@Comment("시작가")
	@Column(name = "start_price", nullable = false)
	private int startPrice;

	@Comment("입찰가")
	@Column(name = "start_price", nullable = false)
	private int bidPrice;
	@Comment("시작일")
	@Column(name = "start_date", nullable = false)
	private LocalDateTime startDate;

	@Comment("마감일")
	@Column(name = "end_date", nullable = false)
	private LocalDateTime endDate;

	@Comment("종료여부 T - 종료 / F - 진행 중")
	@Column(name = "is_ended")
	private boolean isEnded;

	private Auction(int startPrice, int bidPrice, LocalDateTime startDate, LocalDateTime endDate, boolean isEnded) {
		this.startPrice = startPrice;
		this.bidPrice = bidPrice;
		this.startDate = startDate;
		this.endDate = endDate;
		this.isEnded = isEnded;
	}

	public static Auction create(int startPrice, LocalDateTime startDate, LocalDateTime endDate) {
		return new Auction(startPrice, 0, startDate, endDate, false);
	}
```