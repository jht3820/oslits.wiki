OSL™ ITS는 기존 비효율적 사업 관리의 문제점(비표준 및 예산중복)을 해결하고 SW 품질을 향상시킬 수 있는 오픈소스 기반의 SW구축 · 운영 통합관리 솔루션입니다. SW 구축 · 운영 전 생애주기를 단일화된 시스템에서 관리한 DEV-OPS를 구현합니다.

OSL™ ITS는 공공기관 정보시스템 구축에 폭넓게 활용되는 전자정부 표준프레임워크 기반으로 구축되어 있습니다.

오픈소스로 구성되어 지속적으로 업데이트가 될 수 있으며, 다양한 오픈소스 간의 호환이 가능합니다.

HTML5 웹표준 준수로 멀티 브라우저 지원 및 Non-ActiveX 환경을 준수합니다.




## Resources (KOREAN)

* [설치 가이드](https://github.com/jht3820/oslits/blob/master/README_KR.md)
* [전자정부 표준프레임워크 개발환경](https://www.egovframe.go.kr/EgovDevEnvReleaseNote.jsp?menu=3&submenu=2)
* [전자정부 표준프레임임워크 개발환경 다운로드](https://www.egovframe.go.kr/EgovDevEnvRelease_300.jsp?menu=3&submenu=2&leftsub=2)


## Resources (ENGLISH)
* [Installation guide](https://github.com/jht3820/oslits/blob/master/README.md)
* [E-Government Standard Framework Development Environment](https://www.egovframe.go.kr/EgovDevEnvReleaseNote.jsp?menu=3&submenu=2)
* [E-Government Standard Framework Development Environment Download](https://www.egovframe.go.kr/EgovDevEnvRelease_300.jsp?menu=3&submenu=2&leftsub=2)


## Code Sample

OSL™ ITS에서 많이 사용하는 오픈소스로 ax5Grid가 있습니다.

### 그리드 사용예제
<pre>
<code>
var firstGrid = new ax5.ui.grid();
firstGrid.setConfig({
            target: $('[data-ax5grid="first-grid"]'),
            showRowSelector: true,
            sortable:true,
            header: {align:"center"},
            frozenColumnIndex: 3,
            columns: [
			{key: "reqOrd", label: "순번", width: '7%', align: "center"},
			{key: "reqProTypeNm", label: "처리유형", width: '9%', align: "center"},
			{key: "reqNm", label: "요청 제목", width: '25%', align: "left"},
			{key: "reqDesc", label: "요청 내용", width: '38%', align: "left"},
			{key: "reqDtm", label: "요청일", width: '10%', align: "center"},
            ],
            body: {
                align: "center",
                columnHeight: 30,
                onClick: function () {
                	// 클릭 이벤트 처리
                },onDBLClick:function(){
                       // 더블클릭 이벤트 처리
                }
            },
            contextMenu: {
                iconWidth: 20,
                acceleratorWidth: 100,
                itemClickAndClose: false,
                icons: {
                    'arrow': '<i class="fa fa-caret-right"></i>'
                },
                items: [
			{type: "reqDetail", label: "상세보기", icon:"<i class='fa fa-info-circle' aria-hidden='true'></i>"}
                ],
                popupFilter: function (item, param) {
                	var selItem = firstGrid.list[param.doindex];
                	if(typeof selItem == "undefined"){
                		return false;
                	}
                	return true;
                },
                onClick: function (item, param) {
                    // 마우스 우클릭 메뉴에 대한 옵션 지정
                    firstGrid.contextMenu.close();
                }
            } ,
            page: {
                navigationItemCount: 9,
                height: 30,
                display: true,
                firstIcon: '<i class="fa fa-step-backward" aria-hidden="true"></i>',
                prevIcon: '<i class="fa fa-caret-left" aria-hidden="true"></i>',
                nextIcon: '<i class="fa fa-caret-right" aria-hidden="true"></i>',
                lastIcon: '<i class="fa fa-step-forward" aria-hidden="true"></i>',
                onChange: function () {
                   // 페이징시 데이터 조회 처리
                }
            }
        });
</code>
</pre>

setConfig()에 그리드 기본옵션 설정 및 컬럼, 우클릭 메뉴, 페이징 처리에 대한 설정을 합니다.
조회한 데이터를 그리드에 세팅할경우 firstGrid.setData({데이터})를 사용합니다.

