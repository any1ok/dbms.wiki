1.possible call path of the insert/delete operation 1) insert: 만약 현재 노드에 중복된 것을 배제하기위해 find()함수로 노드를 훑어본다 그후 pointer 라는 변수로 레코드를 저장하고 만약 현재 트리가 일체 만들어져있지 않다면 start_new_tree(key, pointer) 이함수로 새로운 트리를 만들고 만약 이미 있따면 가야할 위치를 find_leaf() 함수로 찾은후 오더가 가득찾는지 혹은 아닌지 두가지의 경우의수로 전자라면 insert_into_leaf_after_splitting(root, leaf, key, pointer); 이 함수를 이용해 2번에서 설명할 스플릿을 시작하고 후자라면 찾은 리프에 값을넣고 리턴한다. 2) delete: delete할 정보를 먼저 delete한다. delete할 값을 delete한 후 새로운 root를 정한다. 새로운 root를 정한뒤 그 root에 관해서 delete_entry() 함수 안에서 coalesce_nodes()이함수로 2번문제인 노드를 하거나 redistribute_nodes()(참조 2)을 하여 왼쪽의 정보를 빼오는 것을 선택한다.

2.split insert_into_node_after_splitting 함수는 먼저 할당이 되지않을경우를 대비한 에러문을 만들고 그후 와일문의 insertion_index 로 현재키의 들어가야할 위치를 찾은후 다음 for 문에서 temp 배열을 이용하여 현재 넣을 키를 포함해 다 담은후 그다음 포문 두 개를 사용해 split 의 숫자만큼을 기준으로 사용해 배열을 쪼개 왼쪽 오른쪽 노드를 만든후 오른쪽 0번째 리프의 값을 어른 노드로 사용한다. 그 후 insert_into_parent(1번참조) 하여 끝을 낸다 2.Detail flow of the structure modification (split, merge) merge 머지는 두가지 경우의수 merge 가 일어나는 경우의 수가 1)노드일때와 2)리프 일 때 로 나뉜다 1) n 과 ne 사이의 parent를 n 과 ne 와 함쳐서 루트를 만든다 2) n 과 ne를 합치고 parent를 삭제한다.

참조 1.insert_into_parent : insert_into_new_root() (root까지 splitting을 하게 되어 root또한 새로운 root를 만들어서 insert하게 된다.) 함수를 사용하여 parent를 새로 만들어 parent가 되어야 하는 값을 parent에 넣어준다. 먼저 왼쪽의 있는 노드의 부모를 보고 널이면 insert_int_new_root를 이용하여 부모를 만들어주고 만약 현재 노드가 자리가 남아 넣을수잇으면 insert_int_node를 사용하여 넣고 아니라면 insert_into_node_after_splitting (정보를 tree에 leaf가 아닌 node로 insert하지만 그 전에 tree를 insert할 node를 기준으로 splitting하고 insert하게 된다.) 함수를 사용하여 재귀적으로 위로올라가면 스플릿 해준다.


참조2. redistribute_nodes() : 이함수는 4가지 경우 에 따라 구분하여 흐름이 생긴다 1. neigbor(ne) 의 위치가 n 의 1)왼쪽이냐 2)오른쪽이냐 2. 현재 redistribute 할려는 곳이 1)노드이냐 2)리프이냐 에 따라 다르다. 만약 1-1) 에 2-1) 인 경우 ne 의 가장오른쪽값을 n 의 첫 번째값으로 옮긴다음 그값을 n 의 parent 노드에도 바꾼다 1-2) 2-1) ne 의 0번째 값을 n 의 마지막값에넣고 ne 의 parent를 ne 1번째 값으로 바꾼후 1번째 값을 0번째에 옮기는식으로 왼쪽으로 밀어넣는다. 1-1) 2-2) n의 parent 값을 n의 0번째에 넣고 원래 배열안에있던 것을 오른쪽으로 밀고 ne 의 마지막값을 parent 에 넣는다.


1-2) 2-2) ne 의 0번째값을 parent 에 넣고 parent 의 원래값을 n의 마지막 값에넣는다 이런 형식으로 redistribute를 한다.
상세 함수 설명
start_new_tree : key에 해당하는 root를 가지는 새로운 tree를 만든다. 
insert : 위의 여러 함수를 이용하여 key와 value에 해당하는 정보를 tree에 insert한다.
get_neighbor_index : 입력받는 node의 neighbor_index를 return 하는 함수이다.
adjust_root : delete를 하여 바뀌게 된 root를 구하고 그 전의 root를 삭제한 후 새로운 root를 return 한다. 
coalesce_nodes : node를 delete한 후 새로운 node가 안될 경우 아예 새로 합쳐서 nodes를 만드는 과정이다. 
redistribute_nodes : node를 delete한 후 남을 nodes을 parent들 에게 재분배를 해준다.
delete_entry : key를 tree의 root로 부터 delete한다.
delete : delete할 key가 tree 안에 존재할 경우 그 node를 root에서 delete_entry한다.
destroy_tree_nodes : input받은 root를 tree로 부터 free해준다.
destroy_tree : tree의 root부터 모든 nodes를 destroy해준다. 
(Naïve) designs or required changes for building on-disk b+ tree 현재 b+ 트리는 record 의 위치를 메모리로 받았지만 데이터베이스 시스템을 만들려면 data management를 이용하여 database 에 저장되어있는값을 header의 저장되어있는 offset 값으로 대체할수있도록 하여야 한다.

file management system; open_table() 함수를 사용하여 이 시스템의 테이블을 오픈한다 file_alloc_page() : 프리페이지의 유무를 구분하며 다음 사용할 페이지를 할당한다 file_free_page(): 말그대로 헤더함수의 프리페이지 넣는부분에 넣는다 file_read_page() : 페이지를 파일에서 읽어온다. file_write_page(): 페이지를 파일에 쓴다.
page_t : 페이지안의 메모리 사용을 편의하게 하기위해 만든 구조체 변수이다. head : 헤더함수를 편의하게 만든 구조체변수
안의 코드의 순서와 매커니즘은 기본적으로 같지만 다른점이있다면 메모리로 할당해 끌어오는 원래의 코드와는 다르게 지속적으로 페이지에 저장 그리고 읽어오는 방향으로 사용한다