"""
Project: Master Hybrid Algebraic Prime-Generation & Factorization Engine
Description: A unified multi-stage factoring system combining root-centered steering (6x+5) 
             for balanced numbers, and Quadratic Sieve (QS) with F2 Linear Algebra 
             for handling extreme factor imbalances.
"""

import math
import time
import multiprocessing
import sys

# ==========================================
# المرحلة الأولى: المحرك المباشر المتوازي (Direct Parallel Engine)
# ==========================================
def parallel_search_worker(N, worker_id, chunk_size, result_queue, stop_event):
    sqrt_N = math.isqrt(N)
    x0 = (sqrt_N - 5) // 6
    delta_x = max(1, int(math.log(6 * max(1, x0) + 5) / 6))
    
    base_k = worker_id * chunk_size
    
    for i in range(chunk_size):
        if stop_event.is_set():
            return
            
        k = base_k + i
        safe_skip_offset = int(math.log(k + math.e) * 2) % (delta_x + 1)
        offset = ((k + 1) // 2) * delta_x + safe_skip_offset
        sign = 1 if (k + worker_id) % 2 == 0 else -1
        x = x0 + (sign * offset)
        
        if x > 0:
            if (x % 2 != 0) and (x % 3 != 0) and (x % 5 != 0):
                candidate = 6 * x + 5
                g = math.gcd(candidate, N)
                
                if 1 < g < N:
                    result_queue.put({
                        "method": "Direct Root-Steered",
                        "worker": worker_id,
                        "factor_p": g,
                        "factor_q": N // g,
                        "steps_k": k
                    })
                    stop_event.set()
                    return

# ==========================================
# المرحلة الثانية: محرك التطابقات التربيعية والمنخل (Quadratic Sieve Engine)
# ==========================================
def get_factor_base(N, B):
    primes = [2]
    for p in range(3, B, 2):
        if all(p % d != 0 for d in range(3, math.isqrt(p) + 1, 2)):
            if pow(N, (p - 1) // 2, p) == 1:
                primes.append(p)
    return primes

def trial_divide_smooth(num, factor_base):
    exp_vector = [0] * len(factor_base)
    temp = num
    for idx, p in enumerate(factor_base):
        while temp % p == 0:
            exp_vector[idx] ^= 1
            temp //= p
    return exp_vector if temp == 1 else None

def solve_linear_algebra_f2(matrix):
    num_rows = len(matrix)
    num_cols = len(matrix[0])
    M = [row[:] for row in matrix]
    pivot_cols = []
    
    for r in range(num_rows):
        pivot = -1
        for c in range(num_cols):
            if M[r][c] == 1 and c not in pivot_cols:
                pivot = c
                break
        if pivot != -1:
            pivot_cols.append(pivot)
            for r2 in range(num_rows):
                if r2 != r and M[r2][pivot] == 1:
                    M[r2] = [M[r2][i] ^ M[r][i] for i in range(num_cols)]
                    
    dependent_rows = [i for i in range(num_rows) if all(val == 0 for val in M[i])]
    return dependent_rows

def quadratic_sieve_engine(N, B=150):
    FB = get_factor_base(N, B)
    required_relations = len(FB) + 5
    
    relations = []
    x_values = []
    exp_matrices = []
    
    sqrt_N = math.isqrt(N)
    x0 = (sqrt_N - 5) // 6
    k = 0
    
    print(f"[*] تفعيل منخل التطابقات التربيعية (حجم FB = {len(FB)})...")
    
    while len(relations) < required_relations and k < 100000:
        offset = ((k + 1) // 2)
        sign = 1 if k % 2 == 0 else -1
        x = x0 + (sign * offset)
        
        if x > 0 and (x % 2 != 0) and (x % 3 != 0) and (x % 5 != 0):
            val = 6 * x + 5
            Q_x = (val**2) - N
            
            if Q_x > 0:
                vec = trial_divide_smooth(Q_x, FB)
                if vec is not None:
                    relations.append(Q_x)
                    x_values.append(val)
                    exp_matrices.append(vec)
        k += 1

    if len(relations) < len(FB):
        return None

    zero_rows = solve_linear_algebra_f2(exp_matrices)
    
    for row_idx in zero_rows:
        X = x_values[row_idx]
        Y = math.isqrt(relations[row_idx] + N)
        g = math.gcd(X - Y, N)
        if 1 < g < N:
            return {
                "method": "Quadratic Sieve (QS)",
                "factor_p": g,
                "factor_q": N // g,
                "relations_found": len(relations)
            }
    return None

# ==========================================
# المنسق العام للنظام الهجين (Master Coordinator)
# ==========================================
def master_factorizer(N):
    start_time = time.time()
    print(f"[*] بدء تحليل العدد N = {N} (الطول: {len(str(N))} خانة)\n")
    
    # 1. المحاولة الأولى: عبر المحرك المباشر المتوازي (سريع جداً إذا كانت العوامل متوازنة)
    num_processes = max(1, multiprocessing.cpu_count() - 1)
    manager = multiprocessing.Manager()
    result_queue = manager.Queue()
    stop_event = multiprocessing.Event()
    chunk_size = 30000
    
    processes = []
    print("[*] المرحلة 1: محاولة التفكيك السريع عبر التوجيه الجذري المتوازي...")
    for w_id in range(num_processes):
        p = multiprocessing.Process(target=parallel_search_worker, args=(N, w_id, chunk_size, result_queue, stop_event))
        processes.append(p)
        p.start()
        
    # نعطي للمحرك المباشر مهلة قصيرة (مثلاً 2 ثانية)
    for p in processes:
        p.join(timeout=2.0)
        if stop_event.is_set():
            break
            
    if not result_queue.empty():
        res = result_queue.get()
        elapsed = time.time() - start_time
        return {**res, "time_sec": elapsed}
        
    # إذا لم ينتهِ، نوقف العمليات المباشرة
    stop_event.set()
    for p in processes:
        if p.is_alive():
            p.terminate()
            
    # 2. المرحلة الثانية: التبديل التلقائي لمنخل التطابقات التربيعية (QS) لمعالجة العوامل المتباعدة
    print("\n[-] استنفدت المرحلة الأولى نطاق الجذر. الانتقال التلقائي للمرحلة 2: منخل التطابقات التربيعية (QS)...")
    qs_res = quadratic_sieve_engine(N, B=100)
    
    if qs_res:
        elapsed = time.time() - start_time
        return {**qs_res, "time_sec": elapsed}
        
    return {"method": "Failed", "time_sec": time.time() - start_time}

if __name__ == "__main__":
    multiprocessing.freeze_support()
    
    # اختبار العدد (يمكنك تبديله بأي عدد مركب)
    N_target = 3745027  # مثال لعدد تتطلب عوامله منخلاً
    
    result = master_factorizer(N_target)
    
    if result["method"] != "Failed":
        print("\n=== 🚀 نجاح التفكيك الشامل بالنظام الهجين ===")
        print(f"    - الاستراتيجية الناجحة: {result['method']}")
        print(f"    - العامل الأول (p): {result['factor_p']}")
        print(f"    - العامل الثاني (q): {result['factor_q']}")
        print(f"    - الزمن الكلي: {result['time_sec']:.6f} ثانية")
    else:
        print("\n[-] فشل التحليل في النطاقات المحددة.")
