import os, requests
from concurrent.futures import ThreadPoolExecutor
from flask import Flask, request, jsonify, send_from_directory

app = Flask(__name__, static_folder='.')
OR_KEY = os.environ.get('OR_KEY', '')
GEM_KEY = os.environ.get('GEM_KEY', '')
ADMIN_EMAIL = 'bouhoimran@gmail.com'

JUDGES = ['deepseek/deepseek-v4.1-flash-1017', 'z-ai/glm-5.3-flash', 'qwen/qwen3.8-27b']
FREE_9 = [
    'moonshotai/kimi-k2.6:free', 'nvidia/nemotron-3-ultra:free',
    'nvidia/nemotron-3.5-super-vl:free', 'nvidia/nemotron-3.5-lightning:free',
    'particle-ai/particle-1:free', 'google/gemma-4-31b-it:free',
    'deepseek/deepseek-r1:free', 'qwen/qwq-32b:free', 'meta-llama/llama-3.3-70b-instruct:free'
]
def ask_or(model, msgs, sys_p):
    if not OR_KEY: return None
    try:
        u = 'https://openrouter.ai' + '/api/v1/chat/completions'
        r = requests.post(u, headers={'Authorization': f'Bearer {OR_KEY}', 'Content-Type': 'application/json'},
            json={'model': model, 'messages': [{'role': 'system', 'content': sys_p}] + msgs}, timeout=25)
        return r.json().get('choices', [{}]).get('message', {}).get('content')
    except: return None

def ask_gem(model, parts, sys_p, search=True):
    if not GEM_KEY: return None
    try:
        u = 'https://generativelanguage.googleapis.com' + f'/v1beta/models/{model}:generateContent?key={GEM_KEY}'
        body = {'contents': [{'parts': parts}], 'systemInstruction': {'parts': [{'text': sys_p}]}}
        if search: body['tools'] = [{'googleSearch': {}}]
        r = requests.post(u, json=body, timeout=25)
        return r.json()['candidates'][0]['content']['parts'][0]['text']
    except: return None
@app.route('/')
def home():
    return send_from_directory('.', 'index.html')

@app.route('/api/chat', methods=['POST'])
def chat():
    d = request.json or {}
    q = d.get('msg', '').strip()
    img = d.get('img', '')
    email = d.get('email', '').lower().strip()
    mode = d.get('mode', 'chat')
    hist = d.get('history', [])[-4:]
    if not q and not img: return jsonify({'reply': 'اكتب سؤالك أو أرفق صورة.'})

    parts = [{'text': q or 'حلل هذه الصورة بدقة علمية.'}]
    if img: parts.append({'inlineData': {'mimeType': 'image/jpeg', 'data': img}})
    if mode == 'flow':
        sys = 'Write a highly detailed cinematic English video prompt for Google Flow/Veo. Output ONLY the English prompt.'
        res = ask_gem('gemini-4-hydrogen', parts, sys, False) or ask_or('moonshotai/kimi-k2.6:free', [{'role': 'user', 'content': q}], sys)
        return jsonify({'reply': res or 'تعذر توليد وصف الفيديو.'})

    if email != ADMIN_EMAIL:
        ans = ask_gem('gemini-4-hydrogen', parts, 'أنت yogo&ai، أجب بدقة ووضوح.') or ask_or('moonshotai/kimi-k2.6:free', hist + [{'role': 'user', 'content': q}], 'أنت yogo&ai.')
        return jsonify({'reply': ans or 'المساعد المجاني مشغول حالياً، حاول مجدداً.'})

    sys_pro = 'أنت عضو مجلس علمي وهندسي. استخدم البحث الحي والدقة الرياضية، وإذا طلب المستخدم براءة اختراع اكتب المطالبات (Claims) وجدول المواد.'
    if mode == 'patent': sys_pro = 'أنت فاحص براءات اختراع دولي صارم. حلل الفكرة، اكشف الثغرات، واكتب المطالبات القانونية (Claims) وجدول المكونات.'
    msgs = hist + [{'role': 'user', 'content': q}]
    with ThreadPoolExecutor(max_workers=11) as ex:
        f_or = [ex.submit(ask_or, m, msgs, sys_pro) for m in FREE_9]
        f_g1 = ex.submit(ask_gem, 'gemini-4-hydrogen', parts, sys_pro, True)
        f_g2 = ex.submit(ask_gem, 'gemini-3.5-flash-lite', parts, 'مدقق حقائق علمي ورياضي: لخص الصحيح.', True)
        ops = [f.result() for f in f_or if f.result()] + [x for x in [f_g1.result(), f_g2.result()] if x]

    ctx = f"السؤال: {q}\nآراء الأعضاء الـ 11:\n" + ("\n---\n".join(ops) or "لا يوجد")
    with ThreadPoolExecutor(max_workers=2) as ex:
        j1 = ex.submit(ask_or, JUDGES[1], [{'role': 'user', 'content': ctx}], 'مدقق فيزيائي: احذف الأخطاء ولخص الصحيح.')
        j2 = ex.submit(ask_or, JUDGES[2], [{'role': 'user', 'content': ctx}], 'مدقق رياضي وهندسي: اكشف الثغرات ولخص الأدق.')
        r1, r2 = j1.result() or '', j2.result() or ''

    final = ask_or(JUDGES[0], [{'role': 'user', 'content': f"السؤال: {q}\nتقرير1:\n{r1}\nتقرير2:\n{r2}"}],
        'أنت yogo&ai الحَكَم الأعلى. احسم بين التقريرين وصغ القرار بدقة علمية 100% وأسلوب مرح مع مؤشر الجدوى العلمية في البداية بدون ذكر أسماء النماذج.')
    return jsonify({'reply': final or 'تعذر إتمام الجلسة، تأكد من المفاتيح.'})

if __name__ == '__main__':       app.run(host='0.0.0.0', port=int(os.environ.get('PORT', 5000)))

