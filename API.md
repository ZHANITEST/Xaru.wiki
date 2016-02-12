# 개요
자주 쓰는대도 까먹어서 정리해둠.


## class Cartoon
### this( string id );
생성자 - 만화 id

### string getCoverImage();
만화의 커버이미지 URL 주소 값을 리턴.

### string getTitle();
만화 제목 값을 리턴.

### string[string][] getList();
[ [key:value], [key:value], ...] 스타일로 "n화:url" 리턴.

### string[string] getListByArray();
[key:value, key:value, ...] 스타일로 "n화:url" 리턴.

### void download( string key, string path=".", bool fix_name=true, bool cre_zip=false );
* key
* path: 다운로드 받을 파일경로
* fix_name: 0~9번째까지의 파일들의 서식 적용여부
* cre_zip: ZIP 파일 생성 여부

## enum Category
### SHORT
["단편", "27"]
### WEEK
["주간", "28"]
### WEEK1
["격주", "29"]
### MONTH
["월간", "30"]
### MONTH1
["격월/비정기", "31"]
### ONCE
["단행본","32"]
### END
["완결", "33"]
### ANG
["붕탁", "34"]
### Y
["와이!", "35"]
### OTOKONOKO
["오토코노코+엔솔로지," "36"]
### SHEMALE
["여장소년+엔솔로지", "37"]
### OTOKONOKO1
["오토코노코타임", "38"]
### ANG_END
["붕탁+완결", "39"]