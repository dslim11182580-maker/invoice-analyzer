import streamlit as st
import openai
import json
import base64
import tempfile
import os
import io
from pathlib import Path

st.set_page_config(
    page_title="🧾 인보이스 분석기",
    page_icon="🧾",
    layout="wide",
    initial_sidebar_state="expanded"
)

st.markdown("""
<style>
    .stApp { background-color: #f0f2f6; }
    .main-card { background: white; border-radius: 16px; padding: 24px; box-shadow: 0 2px 12px rgba(0,0,0,0.08); margin-bottom: 20px; }
    .result-card { background: white; border-radius: 16px; padding: 24px; box-shadow: 0 2px 12px rgba(0,0,0,0.08); }
    .metric-box { background: #f8f9ff; border: 1px solid #e0e4ff; border-radius: 12px; padding: 16px 20px; margin: 8px 0; }
    .metric-label { font-size: 12px; color: #6b7280; font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 4px; }
    .metric-value { font-size: 22px; font-weight: 700; color: #1e293b; }
    .metric-box-highlight { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); border: none; border-radius: 12px; padding: 16px 20px; margin: 8px 0; }
    .metric-label-highlight { font-size: 12px; color: rgba(255,255,255,0.8); font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 4px; }
    .metric-value-highlight { font-size: 24px; font-weight: 700; color: white; }
    .badge-high { background: #dcfce7; color: #16a34a; padding: 4px 12px; border-radius: 20px; font-size: 13px; font-weight: 600; }
    .badge-medium { background: #fef9c3; color: #ca8a04; padding: 4px 12px; border-radius: 20px; font-size: 13px; font-weight: 600; }
    .badge-low { background: #fee2e2; color: #dc2626; padding: 4px 12px; border-radius: 20px; font-size: 13px; font-weight: 600; }
    .divider { height: 1px; background: #e5e7eb; margin: 16px 0; }
    .page-title { font-size: 32px; font-weight: 800; color: #1e293b; margin-bottom: 4px; }
    .page-subtitle { font-size: 15px; color: #64748b; margin-bottom: 0; }
    [data-testid="stSidebar"] { background: white; }
    .stButton > button { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; border: none; border-radius: 10px; padding: 10px 24px; font-size: 15px; font-weight: 600; width: 100%; }
    .batch-table { width: 100%; border-collapse: collapse; font-size: 14px; }
    .batch-table th { background: #f8f9ff; padding: 10px 14px; text-align: left; font-weight: 600; color: #374151; border-bottom: 2px solid #e0e4ff; }
    .batch-table td { padding: 10px 14px; border-bottom: 1px solid #f3f4f6; color: #1e293b; }
</style>
""", unsafe_allow_html=True)


def encode_image(image_bytes):
    return base64.b64encode(image_bytes).decode("utf-8")


def pdf_to_image_bytes(pdf_bytes):
    try:
        import pdf2image
        with tempfile.NamedTemporaryFile(delete=False, suffix=".pdf") as tmp:
            tmp.write(pdf_bytes)
            tmp_path = tmp.name
        images = pdf2image.convert_from_path(tmp_path, dpi=200)
        os.unlink(tmp_path)
        buf = io.BytesIO()
        images[0].save(buf, format="JPEG")
        return buf.getvalue()
    except Exception as e:
        st.error(f"PDF 변환 실패: {e}")
        return None


def analyze_invoice(image_bytes, api_key):
    client = openai.OpenAI(api_key=api_key)
    b64 = encode_image(image_bytes)
    prompt = """
    이 인보이스 또는 세금계산서를 분석하여 아래 JSON만 반환하세요. 다른 텍스트는 절대 포함하지 마세요.
    {
        "invoice_date": "날짜 YYYY-MM-DD 형식, 없으면 null",
        "total_amount": "총액 숫자만(쉼표없이), 없으면 null",
        "tax_amount": "세금액 숫자만(쉼표없이), 없으면 null",
        "subtotal_amount": "공급가액/소계 숫자만, 없으면 null",
        "currency": "KRW 또는 USD 또는 EUR 등",
        "invoice_number": "인보이스 번호, 없으면 null",
        "supplier_name": "공급자/발행자 이름, 없으면 null",
        "buyer_name": "구매자/수신자 이름, 없으면 null",
        "confidence": "high 또는 medium 또는 low"
    }
    규칙:
    - 한국 세금계산서: 공급가액 → subtotal_amount, 세액 → tax_amount, 합계금액 → total_amount
    - 금액 숫자에 쉼표, 통화기호 제거
    - 날짜가 여러 개면 발행일 우선
    """
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[{
            "role": "user",
            "content": [
                {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{b64}", "detail": "high"}},
                {"type": "text", "text": prompt}
            ]
        }],
        max_tokens=600,
        temperature=0
    )
    raw = response.choices[0].message.content.strip()
    if "```" in raw:
        raw = raw.split("```")[1]
        if raw.startswith("json"):
            raw = raw[4:]
        raw = raw.split("```")[0].strip()
    return json.loads(raw)


def fmt_amount(value, currency="KRW"):
    if value is None:
        return "—"
    try:
        num = float(str(value).replace(",", ""))
        sym = {"KRW": "₩", "USD": "$", "EUR": "€", "JPY": "¥"}.get(currency, "")
        dec = 0 if currency in ("KRW", "JPY") else 2
        return f"{sym}{num:,.{dec}f}"
    except:
        return str(value)


def confidence_badge(conf):
    labels = {"high": ("badge-high", "✅ 높음"), "medium": ("badge-medium", "⚠️ 보통"), "low": ("badge-low", "❌ 낮음")}
    cls, text = labels.get(conf, ("badge-medium", conf))
    return f'<span class="{cls}">{text}</span>'


with st.sidebar:
    st.markdown("## ⚙️ 설정")
    api_key = st.text_input("OpenAI API Key", type="password", placeholder="sk-...")
    st.markdown("<a href='https://platform.openai.com/api-keys' target='_blank'>🔑 API 키 발급받기</a>", unsafe_allow_html=True)
    st.markdown("---")
    st.markdown("### 📌 사용 방법")
    st.markdown("1. API 키를 입력하세요\n2. 파일을 업로드하세요\n3. **분석 시작** 버튼 클릭\n4. 결과를 확인하세요")
    st.markdown("### 📂 지원 형식")
    st.markdown("JPG · PNG · PDF · WebP")
    st.markdown("---")
    st.info("업로드된 파일은 분석 후 저장되지 않습니다.")


st.markdown("""
<div class="main-card">
    <p class="page-title">🧾 인보이스 분석기</p>
    <p class="page-subtitle">인보이스 또는 세금계산서를 업로드하면 AI가 자동으로 핵심 정보를 추출합니다.</p>
</div>
""", unsafe_allow_html=True)

tab1, tab2 = st.tabs(["📄 단일 분석", "📦 배치 분석"])

with tab1:
    col_left, col_right = st.columns([1, 1], gap="large")
    with col_left:
        st.markdown('<div class="main-card">', unsafe_allow_html=True)
        st.markdown("### 📂 파일 업로드")
        uploaded = st.file_uploader("파일 업로드", type=["jpg", "jpeg", "png", "pdf", "webp"], key="single_upload", label_visibility="collapsed")
        if uploaded:
            raw_bytes = uploaded.read()
            if uploaded.type == "application/pdf":
                st.info("📄 PDF 파일 감지 → 첫 페이지를 분석합니다.")
                img_bytes = pdf_to_image_bytes(raw_bytes)
            else:
                img_bytes = raw_bytes
            if img_bytes:
                st.image(img_bytes, caption=f"📎 {uploaded.name}", use_container_width=True)
        st.markdown('</div>', unsafe_allow_html=True)

    with col_right:
        st.markdown('<div class="result-card">', unsafe_allow_html=True)
        st.markdown("### 🔍 분석 결과")
        if uploaded and img_bytes:
            if not api_key:
                st.warning("⚠️ 사이드바에서 API 키를 입력해주세요.")
            else:
                if st.button("🚀 분석 시작", key="btn_single"):
                    with st.spinner("AI가 분석 중입니다..."):
                        try:
                            result = analyze_invoice(img_bytes, api_key)
                            currency = result.get("currency", "KRW")
                            st.markdown("#### 핵심 정보")
                            st.markdown(f"""
                            <div class="metric-box-highlight">
                                <div class="metric-label-highlight">📅 Invoice Date</div>
                                <div class="metric-value-highlight">{result.get('invoice_date') or '—'}</div>
                            </div>
                            <div class="metric-box-highlight">
                                <div class="metric-label-highlight">💰 Total Amount</div>
                                <div class="metric-value-highlight">{fmt_amount(result.get('total_amount'), currency)}</div>
                            </div>
                            <div class="metric-box-highlight">
                                <div class="metric-label-highlight">🧾 Tax Amount</div>
                                <div class="metric-value-highlight">{fmt_amount(result.get('tax_amount'), currency)}</div>
                            </div>
                            """, unsafe_allow_html=True)
                            st.markdown('<div class="divider"></div>', unsafe_allow_html=True)
                            st.markdown("#### 추가 정보")
                            c1, c2 = st.columns(2)
                            with c1:
                                st.markdown(f"""
                                <div class="metric-box">
                                    <div class="metric-label">📊 Subtotal</div>
                                    <div class="metric-value">{fmt_amount(result.get('subtotal_amount'), currency)}</div>
                                </div>
                                <div class="metric-box">
                                    <div class="metric-label">💱 Currency</div>
                                    <div class="metric-value">{result.get('currency') or '—'}</div>
                                </div>
                                """, unsafe_allow_html=True)
                            with c2:
                                st.markdown(f"""
                                <div class="metric-box">
                                    <div class="metric-label">🔢 Invoice No.</div>
                                    <div class="metric-value" style="font-size:16px">{result.get('invoice_number') or '—'}</div>
                                </div>
                                <div class="metric-box">
                                    <div class="metric-label">✅ 신뢰도</div>
                                    <div style="margin-top:6px">{confidence_badge(result.get('confidence',''))}</div>
                                </div>
                                """, unsafe_allow_html=True)
                            st.markdown(f"""
                            <div class="metric-box">
                                <div class="metric-label">🏢 공급자</div>
                                <div class="metric-value" style="font-size:16px">{result.get('supplier_name') or '—'}</div>
                            </div>
                            <div class="metric-box">
                                <div class="metric-label">👤 구매자</div>
                                <div class="metric-value" style="font-size:16px">{result.get('buyer_name') or '—'}</div>
                            </div>
                            """, unsafe_allow_html=True)
                            st.markdown('<div class="divider"></div>', unsafe_allow_html=True)
                            with st.expander("🗂️ Raw JSON 보기"):
                                st.json(result)
                            st.download_button("📥 JSON 다운로드", data=json.dumps(result, ensure_ascii=False, indent=2), file_name=f"invoice_{Path(uploaded.name).stem}.json", mime="application/json", use_container_width=True)
                        except json.JSONDecodeError:
                            st.error("❌ 파싱 실패. 다시 시도해주세요.")
                        except openai.AuthenticationError:
                            st.error("❌ API 키가 올바르지 않습니다.")
                        except Exception as e:
                            st.error(f"❌ 오류: {str(e)}")
        else:
            st.markdown("""
            <div style="text-align:center; padding:60px 20px; color:#9ca3af;">
                <div style="font-size:48px; margin-bottom:16px">📂</div>
                <div style="font-size:16px">파일을 업로드하면<br>결과가 여기에 표시됩니다.</div>
            </div>
            """, unsafe_allow_html=True)
        st.markdown('</div>', unsafe_allow_html=True)

with tab2:
    st.markdown('<div class="main-card">', unsafe_allow_html=True)
    st.markdown("### 📦 여러 파일 한 번에 분석")
    batch_files = st.file_uploader("여러 파일 선택", type=["jpg", "jpeg", "png", "pdf", "webp"], accept_multiple_files=True, key="batch_upload", label_visibility="collapsed")
    if batch_files:
        st.markdown(f"**{len(batch_files)}개 파일 선택됨**")
        if not api_key:
            st.warning("⚠️ 사이드바에서 API 키를 입력해주세요.")
        else:
            if st.button("🚀 전체 분석 시작", key="btn_batch"):
                results = []
                progress_bar = st.progress(0, text="분석 준비 중...")
                status = st.empty()
                for i, file in enumerate(batch_files):
                    status.info(f"🔍 분석 중: **{file.name}** ({i+1}/{len(batch_files)})")
                    try:
                        raw = file.read()
                        img_b = pdf_to_image_bytes(raw) if file.type == "application/pdf" else raw
                        if img_b:
                            res = analyze_invoice(img_b, api_key)
                            res["filename"] = file.name
                            res["status"] = "✅ 성공"
                        else:
                            res = {"filename": file.name, "status": "❌ 변환 실패"}
                    except Exception as e:
                        res = {"filename": file.name, "status": f"❌ {str(e)}"}
                    results.append(res)
                    progress_bar.progress((i+1)/len(batch_files), text=f"{i+1}/{len(batch_files)} 완료")
                status.success("✅ 전체 분석 완료!")
                rows_html = ""
                csv_rows = []
                for r in results:
                    cur = r.get("currency", "KRW")
                    rows_html += f"<tr><td>{r.get('filename','—')}</td><td>{r.get('invoice_date') or '—'}</td><td>{fmt_amount(r.get('total_amount'), cur)}</td><td>{fmt_amount(r.get('tax_amount'), cur)}</td><td>{cur}</td><td>{r.get('invoice_number') or '—'}</td><td>{r.get('supplier_name') or '—'}</td><td>{r.get('status','—')}</td></tr>"
                    csv_rows.append({"파일명": r.get("filename"), "Invoice Date": r.get("invoice_date"), "Total Amount": r.get("total_amount"), "Tax Amount": r.get("tax_amount"), "Currency": cur, "Invoice No.": r.get("invoice_number"), "공급자": r.get("supplier_name"), "상태": r.get("status")})
                st.markdown(f"""<table class="batch-table"><thead><tr><th>파일명</th><th>날짜</th><th>총액</th><th>세액</th><th>통화</th><th>Invoice No.</th><th>공급자</th><th>상태</th></tr></thead><tbody>{rows_html}</tbody></table>""", unsafe_allow_html=True)
                st.markdown("<br>", unsafe_allow_html=True)
                import pandas as pd
                df = pd.DataFrame(csv_rows)
                c1, c2 = st.columns(2)
                with c1:
                    st.download_button("📥 CSV 다운로드", data=df.to_csv(index=False, encoding="utf-8-sig"), file_name="invoice_results.csv", mime="text/csv", use_container_width=True)
                with c2:
                    st.download_button("📥 JSON 다운로드", data=json.dumps(results, ensure_ascii=False, indent=2), file_name="invoice_results.json", mime="application/json", use_container_width=True)
    else:
        st.markdown("""
        <div style="text-align:center; padding:60px 20px; color:#9ca3af;">
            <div style="font-size:48px; margin-bottom:16px">📦</div>
            <div style="font-size:16px">여러 파일을 선택하면<br>일괄 분석 후 CSV/JSON으로 다운로드할 수 있습니다.</div>
        </div>
        """, unsafe_allow_html=True)
    st.markdown('</div>', unsafe_allow_html=True)
