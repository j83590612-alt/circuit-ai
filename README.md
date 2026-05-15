# ============================================
# circuit-ai
# ============================================

import tkinter as tk
import re

# -----------------------------
# 공식 추천
# -----------------------------
def recommend_formulas(problem):
    text = "📘 추천 공식\n"
    if "병렬" in problem:
        text += "• 병렬저항 : 1/R = 1/R1 + 1/R2 + ...\n"
        text += "• 전류분배 : I = V/R\n"
    if "직렬" in problem:
        text += "• 직렬저항 : R = R1 + R2 + ...\n"
        text += "• 전압분배 : V = IR\n"
    text += "• 옴의 법칙 : V = IR\n"
    return text

# -----------------------------
# 저항값 추출
# -----------------------------
def get_resistor_values(text):
    matches = re.findall(r'(R\d+)\s*=\s*(\d+)', text)
    return {name: float(val) for name, val in matches}

# -----------------------------
# 병렬 계산
# -----------------------------
def parallel_calc(names, Rdict):
    values = [Rdict[n] for n in names]
    inv = sum(1/r for r in values)
    R = 1/inv
    txt = f"\n🔹 {' '.join(names)} 병렬 계산\n"
    txt += "1/R = " + " + ".join([f"1/{Rdict[n]}" for n in names]) + "\n"
    txt += f"R_eq = {round(R,4)} Ω\n"
    return R, txt

# -----------------------------
# 풀이 엔진
# -----------------------------
def solve():
    problem = entry.get()
    result_text = ""

    # 공식 추천
    result_text += recommend_formulas(problem) + "\n"

    V = float(re.findall(r'(\d+)\s*V', problem)[0])
    Rdict = get_resistor_values(problem)

    parallel_groups = re.findall(r'(R\d+(?:\s+R\d+)*)\s*병렬', problem)

    eq_resistors = []
    used = []
    parallel_info = []

    # 병렬 계산
    for group in parallel_groups:
        names = group.split()
        used += names
        R_eq, txt = parallel_calc(names, Rdict)
        result_text += txt
        eq_resistors.append(R_eq)
        parallel_info.append((names, R_eq))

    # 남은 직렬 저항
    remaining = [r for r in Rdict if r not in used]
    for r in remaining:
        eq_resistors.append(Rdict[r])

    # 전체저항
    R_total = sum(eq_resistors)
    result_text += f"\n🔹 전체저항 R_total = {round(R_total,3)} Ω\n"

    # 전체전류
    I_total = V / R_total
    result_text += f"🔹 전체전류 I_total = {round(I_total,3)} A\n"

    # -----------------------------
    # 전압 분배 (직렬)
    # -----------------------------
    result_text += "\n📍 전압 분배\n"
    for r in remaining:
        V_drop = I_total * Rdict[r]
        result_text += f"{r} 전압 = {round(V_drop,3)} V\n"

    # -----------------------------
    # 병렬 전류 분배
    # -----------------------------
    result_text += "\n📍 병렬 전류 분배\n"
    for names, R_eq in parallel_info:
        V_parallel = I_total * R_eq
        result_text += f"\n병렬 그룹 전압 = {round(V_parallel,3)} V\n"
        for n in names:
            I_branch = V_parallel / Rdict[n]
            result_text += f"{n} 전류 = {round(I_branch,3)} A\n"

    result.set(result_text)

# -----------------------------
# GUI
# -----------------------------
root = tk.Tk()
root.title("회로 풀이 AI v6")

tk.Label(root, text="회로 문제 입력").pack()
entry = tk.Entry(root, width=60)
entry.pack()

tk.Button(root, text="풀이하기", command=solve).pack()

result = tk.StringVar()
tk.Label(root, textvariable=result, justify="left").pack()

root.mainloop()
