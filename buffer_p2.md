init_db(): 버퍼의 개수를 설정
close_table(): 버퍼에있는 특정테이블을 전부 파일에쓴후 버퍼에서 삭제함
shutdown_db(): 버퍼의 모든것을 삭제
find_space(): LRU 법칙에따라 다음레코드를 버퍼에 넣을수있게 만들어줌
buffer_read_page:
buffer_write_page: 둘다 LRU 방식의 의거하여 레코드의 입출력을 도와줌

typedef struct buffer {
	//union {
	page_t* frame;
		//header_page_t * head_frame; //페이지
	//};
	int table_id; //테이블아이디
	int page_num; // 페이지 넘버
	int is_dirty; // dirty 상태인지(버퍼와 디스크의 레코드값이 다른상태)
	int is_pinned; //핀이 꼽혀있는지(현재 읽고있는상태인지)

}buffer;

typedef struct buf_frame {
	vector <buffer*> buf; 
	header_page_t * header[11];
	int size; // 버퍼의 크기
	
	int page_num; //페이지의 개수
	int head_num;  //헤드의 개수
	pagenum_t free; //프리페이지의 페이지넘버
}buf_frame;

extern buf_frame buf_m;