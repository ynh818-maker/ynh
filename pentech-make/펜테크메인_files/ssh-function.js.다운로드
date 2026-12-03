/* ================================ [FUNCTION] ================================ */

/**
 * 슬라이드 애니메이션 중지 및 초기화
 * 
 * @param {HTMLElement} element - 애니메이션을 중단할 요소
 */
function slideStop(element) {
    if (animationMap.has(element)) {
        let animation = animationMap.get(element);
        cancelAnimationFrame(animation.requestId);
        clearTimeout(animation.timeoutId);
        element.style.transition = "none";
        animationMap.delete(element);
    }
}

/**
 * 대상 요소를 위로 슬라이드 업하여 숨김
 * 
 * @param {HTMLElement} element - 숨길 요소
 * @param {number} [duration=0.4] - 애니메이션 지속 시간 (초)
 */
function slideUp(element, duration = 0.4) {
    slideStop(element);
    element.style.transition = `height ${duration}s ease-out, opacity ${duration}s ease-out`;
    element.style.height = element.offsetHeight + "px";
    element.offsetHeight;
    element.style.overflow = "hidden";
    element.style.height = "0";
    element.style.opacity = "0";

    let timeoutId = setTimeout(() => {
        element.style.display = "none";
        animationMap.delete(element);
    }, duration * 1000);

    animationMap.set(element, {
        timeoutId,
        requestId: requestAnimationFrame(() => {})
    });
}

/**
 * 대상 요소를 아래로 슬라이드 다운하여 표시
 * 
 * @param {HTMLElement} element - 표시할 요소
 * @param {number} [duration=0.4] - 애니메이션 지속 시간 (초)
 */
function slideDown(element, duration = 0.4) {
    slideStop(element);
    element.style.removeProperty("display");
    let display = window.getComputedStyle(element).display;

    if (display === "none") display = "block";
    element.style.display = display;

    let height = element.scrollHeight;
    element.style.height = "0";
    element.style.overflow = "hidden";
    element.style.opacity = "0";
    element.offsetHeight;
    element.style.transition = `height ${duration}s ease-out, opacity ${duration}s ease-out`;
    element.style.height = height + "px";
    element.style.opacity = "1";

    let timeoutId = setTimeout(() => {
        element.style.removeProperty("height");
        element.style.removeProperty("overflow");
        element.style.removeProperty("opacity");
        element.style.removeProperty("transition");
        animationMap.delete(element);
    }, duration * 1000);

    animationMap.set(element, {
        timeoutId,
        requestId: requestAnimationFrame(() => {})
    });
}

/**
 * 마우스 위치에 따라 커서에 hover 스타일 적용
 * 
 * @param {MouseEvent} e - 마우스 이벤트 객체
 */
function updateCursor(e) {
    mouseX = e.clientX;
    mouseY = e.clientY;
    let target = e.target,
        style = window.getComputedStyle(target);
    if (document.querySelector("#cursor")) {
        if (
            target.tagName === "A" ||
            target.tagName === "BUTTON" ||
            target.tagName === "INPUT" ||
            target.tagName === "TEXTAREA" ||
            target.tagName === "SELECT" ||
            style.cursor === "pointer"
        ) {
            cursor.classList.add("hover");
        } else {
            cursor.classList.remove("hover");
        }
    }
}

/**
 * 사용자 지정 커서를 따라 자연스럽게 움직이도록 애니메이션 처리
 * 
 * @returns {void}
 */
function animateCursor() {
    const deltaX = mouseX - cursorX;
    const deltaY = mouseY - cursorY;

    cursorX += deltaX * 0.2;
    cursorY += deltaY * 0.2;

    if (document.querySelector("#cursor")) {
        cursor.style.transform = `translate(${cursorX}px, ${cursorY}px)`;
    }
    requestAnimationFrame(animateCursor);
}

/**
 * 최상단으로 부드럽게 스크롤
 * 
 * @returns {void}
 */
function scrollToTop() {
    if (document.querySelector(".fullpage-wrapper")) {
        $.fn.fullpage.moveTo(1);
    } else {
        window.scrollTo({
            top: 0,
            behavior: "smooth"
        });
    }
}

/**
 * 부드러운 스크롤 이동 (easeInOutQuad 적용)
 * 
 * @param {number} targetY - 이동할 Y 좌표
 * @param {number} [duration=500] - 애니메이션 지속 시간 (ms)
 */
function smoothScrollTo(targetY, duration = 500) {
    const startY = window.scrollY;
    const difference = targetY - startY;
    const startTime = performance.now();

    function easeInOutQuad(t) {
        return t < 0.5 ? 2 * t * t : -1 + (4 - 2 * t) * t;
    }

    function scrollStep(timestamp) {
        const elapsed = timestamp - startTime;
        const progress = Math.min(elapsed / duration, 1);
        const easedProgress = easeInOutQuad(progress);
        window.scrollTo(0, startY + difference * easedProgress);

        if (progress < 1) {
            requestAnimationFrame(scrollStep);
        }
    }

    requestAnimationFrame(scrollStep);
}

/**
 * 입력값이 공백이 아닌지 확인
 * 
 * @param {HTMLInputElement|HTMLTextAreaElement} el - 입력 요소
 * @returns {boolean} - 유효한 값이면 true
 */
function isInputValid(el) {
    if (el.value.trim().length === 0) {
        el.focus();
        return false;
    }
    return true;
}

/**
 * 다양한 타입의 입력값 유효성 검사
 * 
 * @param {HTMLElement} el - 입력 요소
 * @param {string} type - 유효성 검사 타입 ("num", "email", "checkbox")
 * @param {string} emptyMsg - 값이 없을 때의 메시지
 * @param {string} invalidMsg - 형식이 잘못되었을 때 메시지
 * @returns {boolean} - 유효하면 true
 */
function validateInput(el, type, emptyMsg, invalidMsg) {
    let value = el.value.trim(),
        num = /[0-9]/,
        email = /^[0-9a-zA-Z]([-_.]?[0-9a-zA-Z])*@[0-9a-zA-Z]([-_.]?[0-9a-zA-Z])*\.[a-zA-Z]{2,3}$/i;
    lenis.stop();
    if (type !== "checkbox" && !isInputValid(el)) {
        el.focus();
        lenis.start();
        alert(emptyMsg);
        return false;
    }

    if (type === "num" && (!num.test(value) || value.length < 11)) {
        el.focus();
        lenis.start();
        alert(invalidMsg);
        return false;
    }

    if (type === "email" && !email.test(value)) {
        el.focus();
        lenis.start();
        alert(invalidMsg);
        return false;
    }

    if (type === "checkbox" && !el.checked) {
        el.focus();
        lenis.start();
        alert(emptyMsg);
        return false;
    }

    lenis.start();
    return true;
}

/**
 * 전화번호 입력값 자동 하이픈 처리
 * 
 * @param {HTMLInputElement} target - 입력 요소
 */
function autoHyphen(target) {
    let value = target.value.replace(/[^0-9]/g, '');
    const maxLength = parseInt(target.getAttribute("maxlength"));
    if (!isNaN(maxLength) && value.length > maxLength) {
        value = value.slice(0, maxLength);
    }
    value = value.replace(/^(\d{2,3})(\d{3,4})(\d{4})$/, "$1-$2-$3");
    target.value = value;
}

/**
 * 해당 셀렉터가 존재하는지 확인
 * 
 * @param {string} selector - 요소의 선택자 (".class" 또는 "#id" 형태가 아니면 자동으로 클래스 적용)
 * @returns {boolean} - 존재하면 true
 */
function doesElementExist(selector) {
    let n = selector.includes(".") || selector.includes("#") ? selector : "." + selector;
    return !!document.querySelector(n);
}

/**
 * 현재 페이지가 특정 파일명과 일치하는지 확인
 * 
 * @param {string} htmlName - 비교할 HTML 파일 이름 (확장자 생략 가능)
 * @returns {boolean} - 현재 페이지와 이름이 같으면 true
 */
function isCurrentPage(htmlName) {
    let n = htmlName.includes(".html") ? htmlName : htmlName + ".html";
    return n === location.href.split('/').pop();
}

/**
 * 이전 경로가 /list를 포함하면 뒤로, 아니면 지정된 URL로 이동
 * 
 * @param {string} url - 이동할 기본 URL
 */
function historyBack(url) {
    if (document.referrer.includes("/list")) {
        history.back();
    } else {
        location.href = url;
    }
}

/**
 * SVG stroke-dasharray 값을 계산
 * 
 * @param {number} svgSize - SVG 뷰박스 또는 외경 크기
 * @param {number} strokeWidth - 선 굵기
 * @returns {string} - 둘레 길이 (소수점 두 자리)
 */
function getStrokeDasharray(svgSize, strokeWidth) {
    const radius = svgSize / 2;
    const circumference = 2 * Math.PI * radius;
    return circumference.toFixed(2);
}

/**
 * 숫자를 증가시키며 애니메이션 출력
 * 
 * @param {HTMLElement} element - 숫자가 들어있는 요소
 * @param {number} duration - 전체 애니메이션 시간 (ms)
 * @param {string} [unit="%"] - 단위 문자열
 */
function animateCounter(element, duration, unit = "%") {
    let target = parseFloat(element.innerText);
    if (isNaN(target) || target <= 0) {
        element.innerText = target + unit;
        return;
    }

    let count = 0;
    let intervalTime = duration / target;

    let interval = setInterval(() => {
        if (count >= target) {
            clearInterval(interval);
            element.innerText = target + unit;
        } else {
            count++;
            element.innerText = count + unit;
        }
    }, intervalTime);
}

/**
 * 텍스트를 글자 단위로 분리한 후 애니메이션을 적용합니다.
 * 
 * @param {string} selector - 대상 요소의 CSS 선택자
 * @param {object} options - 애니메이션 설정 옵션
 *   @param {boolean} [options.animate=false] - 애니메이션 실행 여부
 *   @param {string} [options.animate=parent_class] - 애니메이션 완료 시 부모 class
 *   @param {number} [options.duration=100] - 각 글자 애니메이션 지연(ms)
 *   @param {string} [options.order="default"] - 애니메이션 순서 ("default" | "random")
 */
function splitText(selector, options = {
    animate: false,
    duration: 100,
    parent_class: "content",
    order: "default"
}) {
    if (!document.querySelector(selector)) return;

    let elements = document.querySelectorAll(selector);

    elements.forEach(el => {
        let fullHtml = el.innerHTML;
        el.innerHTML = "";

        let lines = fullHtml.split(/<br\s*\/?>/i);
        let spans = [];

        lines.forEach((line, idx) => {
            line = line.replace(/&nbsp;/g, "\u00A0");

            [...line].forEach(char => {
                const span = document.createElement("span");
                span.innerText = char;
                el.appendChild(span);
                spans.push(span);
            });

            if (idx !== lines.length - 1) {
                el.appendChild(document.createElement("br"));
            }
        });

        if (options.animate) {
            if (options.order === "random") {
                for (let i = spans.length - 1; i > 0; i--) {
                    const j = Math.floor(Math.random() * (i + 1));
                    [spans[i], spans[j]] = [spans[j], spans[i]];
                }
            }

            spans.forEach((span, index) => {
                setTimeout(() => {
                    span.classList.add('active');
                    if (index === spans.length - 1) {
                        setTimeout(() => {
                            const content = el.closest(parent_class);
                            if (content) content.classList.add('active');
                        }, options.duration);
                    }
                }, options.duration * index);
            });
        }
    });
}

/**
 * 두 개의 Swiper 인스턴스를 서로 컨트롤하도록 연결
 * 
 * @param {Swiper} selector1 - 첫 번째 Swiper 인스턴스
 * @param {Swiper} selector2 - 두 번째 Swiper 인스턴스
 */
function swiperControllerControl(selector1, selector2) {
    selector1.controller.control = selector2;
    selector2.controller.control = selector1;
}

/**
 * 선택한 요소 안의 숫자를 0부터 목표값까지 카운트 애니메이션
 * 
 * @param {string} selector - 카운트할 대상 요소 선택자 (기본값: ".count span")
 * @param {number} delay - 애니메이션 시작 전 대기 시간 (ms, 기본값: 500)
 * @param {number} duration - 각 요소의 카운트 업에 걸리는 시간 (ms, 기본값: 2000)
 */
function startCount(selector, delay = 500, duration = 2000) {
    // 초기 세팅
    counters = [];
    document.querySelectorAll(selector).forEach(el => {
        let target = Number(el.innerText.replace(/,/g, "").trim());
        counters.push({
            el,
            target,
            duration,
            startTime: null
        });
        el.innerText = "0"; // 초기화
    });

    // 애니메이션 루프
    function animateAll(timestamp) {
        let allDone = true;

        counters.forEach(counter => {
            if (!counter.startTime) counter.startTime = timestamp;
            let progress = Math.min((timestamp - counter.startTime) / counter.duration, 1);
            let current = Math.floor(progress * counter.target);
            counter.el.innerText = current.toLocaleString();

            if (progress < 1) {
                allDone = false;
            }
        });

        if (!allDone) {
            requestAnimationFrame(animateAll);
        }
    }

    // 딜레이 후 실행
    setTimeout(() => {
        requestAnimationFrame(animateAll);
    }, delay);
}

/**
 * YouTube 영상 URL로부터 썸네일 이미지 URL을 반환하는 함수
 *
 * - 지원 형태:
 *   1. 일반 링크: https://www.youtube.com/watch?v=코드
 *   2. 공유 링크: https://youtu.be/코드
 *   3. 임베드 링크: https://www.youtube.com/embed/코드
 *   4. 코드만 입력: 코드
 *
 * @param {string} url - YouTube 영상 URL 또는 영상 코드
 * @returns {string|null} - 썸네일 이미지 URL (올바르지 않은 경우 null 반환)
 */

function getYouTubeThumbnail(url) {
    if (!url) return null;

    // 1️⃣ 영상 코드 추출 정규식
    const regex =
        /(?:youtube\.com\/(?:.*v=|embed\/)|youtu\.be\/|^)([a-zA-Z0-9_-]{11})/;

    const match = url.match(regex);

    if (match && match[1]) {
        const videoId = match[1];
        return `https://img.youtube.com/vi/${videoId}/hqdefault.jpg`;
    } else {
        return null; // 올바른 링크가 아닐 때
    }
}


/**
 * Anchor 메뉴 스크롤 및 중앙 기준 활성화
 * 
 * - 클릭 시 해당 content가 화면 중앙으로 이동
 * - 스크롤 시 화면 중앙에 가장 가까운 섹션에 active 클래스 부여
 * - 페이지 끝에 도달하면 마지막 메뉴 자동 활성화
 * - Lenis 스크롤 사용 가능
 * - 반응형 기준(minWidth)을 옵션으로 지정 가능
 * 
 * @param {Object} options
 * @param {number} options.minWidth - 스크롤/활성화가 적용되는 최소 화면 너비 (기본값: 1024)
 *                                   0으로 설정하면 모든 화면에서 적용
 * 
 * 사용 예시:
 * initAnchorMenuScroll();             // 기본값 사용 (1024px 이상)
 * initAnchorMenuScroll({ minWidth: 0 }); // 모든 화면에서 적용
 */
function initAnchorMenuScroll(options = {}) {
    const { minWidth = 1024 } = options;

    if (!doesElementExist(".anchor_menu")) return;

    const anchor_menu = document.querySelectorAll(".anchor_menu li a");
    const anchor_content = document.querySelectorAll(".content.anchor");

    let isClickScrolling = false;
    let scrollTimer = null;

    function updateActiveMenu(index) {
        anchor_menu.forEach(btn => btn.parentElement.classList.remove("active"));
        const target = anchor_menu[index];
        if (target) target.parentElement.classList.add("active");
    }

    anchor_menu.forEach((el, index) => {
        el.addEventListener("click", (e) => {
            e.preventDefault();
            isClickScrolling = true;

            updateActiveMenu(index);

            const target = anchor_content[index];
            if (target) {
                const headerH = document.querySelector("header")?.offsetHeight || 0;
                const elRect = target.getBoundingClientRect();
                const targetTop = elRect.top + window.scrollY;
                const centerOffset = (window.innerHeight / 2) - (elRect.height / 2);
                const scrollTarget = targetTop - headerH - centerOffset;

                if (typeof lenis !== "undefined" && lenis?.scrollTo) {
                    lenis.scrollTo(scrollTarget, { offset: 0, duration: 1.1 });
                } else {
                    window.scrollTo({
                        top: scrollTarget,
                        behavior: "smooth",
                    });
                }
            }

            clearTimeout(scrollTimer);
            scrollTimer = setTimeout(() => {
                isClickScrolling = false;
            }, 1100);
        });
    });

    function onScroll() {
        if (isClickScrolling) return;

        const scrollY = window.scrollY || window.pageYOffset;
        const windowH = window.innerHeight;
        const docH = Math.max(document.body.scrollHeight, document.documentElement.scrollHeight);
        const scrollBottom = scrollY + windowH;
        const centerY = scrollY + windowH / 2;

        if (scrollBottom >= docH - 2) {
            updateActiveMenu(anchor_content.length - 1);
            return;
        }

        let activeIndex = 0;
        let minDistance = Infinity;

        anchor_content.forEach((el, i) => {
            const rect = el.getBoundingClientRect();
            const elCenter = rect.top + scrollY + rect.height / 2;
            const distance = Math.abs(centerY - elCenter);
            if (distance < minDistance) {
                minDistance = distance;
                activeIndex = i;
            }
        });

        updateActiveMenu(activeIndex);
    }

    function handleScrollEvent() {
        if (window.innerWidth > minWidth) {
            onScroll();
        }
    }

    window.addEventListener("scroll", handleScrollEvent);
    handleScrollEvent();
}




/**
 * 지정한 팝업 클래스명에 따라 열기/닫기 및 외부 클릭 시 닫기 기능을 설정하는 함수
 *
 * - 클래스명 규칙:
 *   1. 팝업 요소: .popupClass (예: .ethical_popup)
 *   2. 열기 버튼: .popupClass_open (예: .ethical_popup_open)
 *   3. 닫기 버튼: .close (팝업 내부)
 *
 * - 주요 기능:
 *   1. 열기 버튼 클릭 시 → 팝업 활성화 + Lenis 스크롤 정지
 *   2. 닫기 버튼 클릭 시 → 팝업 비활성화 + Lenis 스크롤 재개
 *   3. 팝업 외부 영역 클릭 시 → 팝업 비활성화 + Lenis 스크롤 재개
 *
 * - 안전 장치:
 *   - 팝업 또는 열기 버튼이 없을 경우 함수 즉시 종료
 *   - 닫기 버튼이 없어도 오류 없이 동작 (optional chaining 사용)
 *
 * @param {string} popupClass - 팝업의 클래스명 (예: 'ethical_popup', 'inquiry_popup')
 * @returns {void}
 */
function setupPopup(popupClass) {
    const popup = document.querySelector(`.${popupClass}`);
    const openBtn = document.querySelector(`.${popupClass}_open`);
    const closeBtn = popup?.querySelector(".close");

    // 팝업 또는 열기 버튼이 없을 경우 종료
    if (!popup || !openBtn) return;

    // 팝업 열기
    openBtn.addEventListener("click", (e) => {
        e.preventDefault();
        popup.classList.add("active");
        lenis.stop();
    });

    // 닫기 버튼 클릭 시 팝업 닫기
    closeBtn?.addEventListener("click", (e) => {
        e.preventDefault();
        popup.classList.remove("active");
        lenis.start();
    });

    // 팝업 외부 클릭 시 닫기
    popup.addEventListener("click", (e) => {
        if (e.target === popup) {
            popup.classList.remove("active");
            lenis.start();
        }
    });
}


/**
 * AOS, Lenis refresh하는 함수
 * 
 * @param {number} delay - 대기 시간 (ms, 기본값: 0)
 */
function DOMContentLoadedRefresh(delay){
    let DOMContentLoadedRefresh = setTimeout(() => {
        AOS.refresh();
        lenis.resize();
        clearTimeout(DOMContentLoadedRefresh)
    }, delay);
}


