<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kalkulator Jarak Gangguan</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .input-group {
            display: flex;
            align-items: center;
            background-color: #f1f5f9; /* slate-100 */
            border-radius: 0.5rem; /* rounded-lg */
            border: 1px solid #cbd5e1; /* slate-300 */
        }
        .input-field {
            border: none;
            background: transparent;
            padding: 0.75rem;
            width: 100%;
            outline: none;
        }
        .input-field:read-only {
            background-color: #e2e8f0; /* slate-200 */
            cursor: not-allowed;
        }
        .input-unit {
            padding: 0.75rem;
            color: #475569; /* slate-600 */
            background-color: #e2e8f0; /* slate-200 */
            border-left: 1px solid #cbd5e1; /* slate-300 */
        }
        .phase-label {
             padding: 0.75rem;
            color: #fff;
            font-weight: bold;
            border-right: 1px solid #cbd5e1; /* slate-300 */
        }
        .phase-r { background-color: #ef4444; /* red-500 */ }
        .phase-s { background-color: #eab308; /* yellow-500 */ }
        .phase-t { background-color: #3b82f6; /* blue-500 */ }
        .phase-n { background-color: #64748b; /* slate-500 */ }

        select {
            -webkit-appearance: none;
            -moz-appearance: none;
            appearance: none;
            background-image: url("data:image/svg+xml,%3csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 20 20'%3e%3cpath stroke='%236b7280' stroke-linecap='round' stroke-linejoin='round' stroke-width='1.5' d='M6 8l4 4 4-4'/%3e%3c/svg%3e");
            background-position: right 0.5rem center;
            background-repeat: no-repeat;
            background-size: 1.5em 1.5em;
            padding-right: 2.5rem;
        }
        .transition-all {
            transition: all 0.3s ease-in-out;
        }
        .hidden-section {
            max-height: 0;
            opacity: 0;
            visibility: hidden;
            margin-bottom: 0 !important;
            overflow: hidden;
        }
        .visible-section {
             max-height: 200px; /* Cukup besar untuk menampung konten */
            opacity: 1;
            visibility: visible;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 flex items-center justify-center min-h-screen p-4">

    <div class="w-full max-w-2xl mx-auto bg-white shadow-2xl rounded-2xl overflow-hidden">
        <!-- Header -->
        <div class="p-6 sm:p-8 bg-slate-800 text-white">
            <h1 class="text-2xl sm:text-3xl font-bold">Kalkulator Jarak Titik Gangguan</h1>
            <p class="mt-2 text-slate-300">Estimasi lokasi gangguan pada jaringan distribusi 20 kV berdasarkan metode impedansi.</p>
            <p class="mt-4 text-xs text-slate-400">Ori App By Ryan Iskandar ( UP3 Karawang ) 9110037L</p>
        </div>

        <!-- Form Input -->
        <div class="p-6 sm:p-8 space-y-6">
            <div>
                <h2 class="text-xl font-semibold text-slate-700 mb-4 border-b pb-2">Parameter Gangguan & Jaringan</h2>
                
                <!-- Pilihan Jenis Gangguan -->
                 <div class="mb-4">
                    <label for="faultType" class="block text-sm font-medium text-slate-600 mb-2">Jenis Gangguan</label>
                    <select id="faultType" class="w-full p-3 bg-slate-100 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                        <option value="slg" selected>Ground Faulth</option>
                        <option value="ll">OCR 2 Phasa</option>
                        <option value="3p">OCR 3 Phasa</option>
                    </select>
                </div>
                
                <!-- Input NGR (Neutral Grounding Resistor) -->
                <div id="ngrSection" class="mb-4 transition-all hidden-section">
                    <label for="ngrValue" class="block text-sm font-medium text-slate-600 mb-2">Tahanan NGR (R<sub>NGR</sub>)</label>
                    <div class="input-group">
                        <input type="number" id="ngrValue" class="input-field" placeholder="Contoh: 12" value="12">
                        <span class="input-unit">&Omega;</span>
                    </div>
                </div>

                <!-- Input Arus Gangguan per Fasa -->
                <div class="mb-4">
                    <label class="block text-sm font-medium text-slate-600 mb-2">Arus Gangguan per Fasa (I<sub>g</sub>)</label>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div class="input-group"><span class="phase-label phase-r">R</span><input type="number" id="faultCurrentR" class="input-field" placeholder="Arus Fasa R" value="550"><span class="input-unit">A</span></div>
                        <div class="input-group"><span class="phase-label phase-s">S</span><input type="number" id="faultCurrentS" class="input-field" placeholder="Arus Fasa S" value="0"><span class="input-unit">A</span></div>
                        <div class="input-group"><span class="phase-label phase-t">T</span><input type="number" id="faultCurrentT" class="input-field" placeholder="Arus Fasa T" value="0"><span class="input-unit">A</span></div>
                        <div class="input-group"><span class="phase-label phase-n">N</span><input type="number" id="faultCurrentN" class="input-field" placeholder="Arus Netral" value="550"><span class="input-unit">A</span></div>
                    </div>
                </div>

                <!-- Input Tegangan -->
                <div class="mb-4">
                    <label for="voltage" class="block text-sm font-medium text-slate-600 mb-2">Tegangan Jaringan (V<sub>L-L</sub>)</label>
                    <div class="input-group"><input type="number" id="voltage" class="input-field" value="20"><span class="input-unit">kV</span></div>
                </div>

                <!-- Pilihan Kapasitas Trafo -->
                <div class="mb-4">
                    <label for="trafoCapacity" class="block text-sm font-medium text-slate-600 mb-2">Kapasitas Trafo Gardu Induk</label>
                    <select id="trafoCapacity" class="w-full p-3 bg-slate-100 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                        <option value="60" selected>60 MVA</option>
                        <option value="30">30 MVA</option>
                    </select>
                    <p class="text-xs text-slate-500 mt-2">Impedansi sumber dihitung otomatis berdasarkan kapasitas trafo (asumsi %Z=12.5, X/R=15).</p>
                </div>

                <!-- Input Impedansi Saluran -->
                <div>
                    <div class="mb-4">
                        <label for="conductorType" class="block text-sm font-medium text-slate-600 mb-2">Pilih Jenis & Penampang Konduktor</label>
                        <select id="conductorType" class="w-full p-3 bg-slate-100 border border-slate-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                            <optgroup label="Saluran Udara (Overhead)">
                                <option value="aaac-70">AAAC 70 mm²</option>
                                <option value="aaac-150" selected>AAAC 150 mm²</option>
                                <option value="aaac-240">AAAC 240 mm²</option>
                                <option value="aaacs-70">AAACS 70 mm²</option>
                                <option value="aaacs-150">AAACS 150 mm²</option>
                                <option value="aaacs-240">AAACS 240 mm²</option>
                            </optgroup>
                            <optgroup label="Kabel Tanah (Underground)">
                                <option value="ug-al-150">Aluminium 150 mm²</option>
                                <option value="ug-al-240">Aluminium 240 mm²</option>
                                <option value="ug-al-300">Aluminium 300 mm²</option>
                            </optgroup>
                            <optgroup label="Lainnya">
                                <option value="custom">Input Manual</option>
                            </optgroup>
                        </select>
                    </div>

                    <label class="block text-sm font-medium text-slate-600 mb-2">Impedansi Saluran per km (z<sub>l</sub>)</label>
                     <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div class="input-group"><span class="input-unit">r</span><input type="number" id="lineR" class="input-field" value="0.358" step="0.001"><span class="input-unit">&Omega;/km</span></div>
                        <div class="input-group"><span class="input-unit">x</span><input type="number" id="lineX" class="input-field" value="0.265" step="0.001"><span class="input-unit">&Omega;/km</span></div>
                    </div>
                </div>
            </div>

            <!-- Tombol Hitung -->
            <button id="calculateBtn" class="w-full bg-blue-600 text-white font-bold py-3 px-4 rounded-lg hover:bg-blue-700 focus:outline-none focus:ring-4 focus:ring-blue-300 transition-all duration-300 text-lg shadow-lg">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 inline-block mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 7h6m0 10v-3m-3 3h.01M9 17h.01M9 14h.01M12 14h.01M15 14h.01M9 10h.01M12 10h.01M15 10h.01M3 7h18a2 2 0 012 2v10a2 2 0 01-2 2H3a2 2 0 01-2-2V9a2 2 0 012-2z" /></svg>
                Hitung Jarak
            </button>
        </div>

        <!-- Hasil -->
        <div id="result" class="p-6 sm:p-8 bg-slate-100 hidden">
            <h2 class="text-xl font-semibold text-slate-700 mb-4">Hasil Perhitungan</h2>
            <div id="result-success" class="bg-green-100 border-l-4 border-green-500 text-green-800 p-4 rounded-r-lg hidden" role="alert">
                <p class="font-bold text-lg">Perkiraan Jarak ke Titik Gangguan:</p>
                <p class="text-3xl font-bold mt-2"><span id="distanceValue"></span> km</p>
                <p class="text-sm mt-2 text-slate-600" id="calculationBasis"></p>
            </div>
            <div id="result-error" class="bg-red-100 border-l-4 border-red-500 text-red-800 p-4 rounded-r-lg hidden" role="alert">
                <p class="font-bold">Terjadi Kesalahan</p>
                <p id="errorMessage"></p>
            </div>
        </div>
    </div>

    <script>
        // --- Data default impedansi ---
        const trafoData = {
            '60': { r: 0.055, x: 0.825 }, '30': { r: 0.111, x: 1.665 }
        };
        const conductorData = {
            'aaac-70': { r: 0.568, x: 0.391 }, 
            'aaac-150': { r: 0.358, x: 0.265 }, 
            'aaac-240': { r: 0.393, x: 0.161 },
            'aaacs-70': { r: 0.568, x: 0.391 }, 
            'aaacs-150': { r: 0.358, x: 0.265 }, 
            'aaacs-240': { r: 0.393, x: 0.161 },
            'ug-al-150': { r: 0.328, x: 0.265 }, 
            'ug-al-240': { r: 0.308, x: 0.162 },
            'ug-al-300': { r: 0.294, x: 0.130 }
        };

        // --- Ambil elemen dari DOM ---
        const calculateBtn = document.getElementById('calculateBtn');
        const resultDiv = document.getElementById('result');
        const resultSuccessDiv = document.getElementById('result-success');
        const resultErrorDiv = document.getElementById('result-error');
        const distanceValueSpan = document.getElementById('distanceValue');
        const calculationBasisP = document.getElementById('calculationBasis');
        const errorMessageP = document.getElementById('errorMessage');
        
        const conductorSelect = document.getElementById('conductorType');
        const faultTypeSelect = document.getElementById('faultType');
        const ngrSection = document.getElementById('ngrSection');
        const lineRInput = document.getElementById('lineR');
        const lineXInput = document.getElementById('lineX');

        // --- Fungsi untuk menampilkan/menyembunyikan input NGR ---
        function toggleNgrInput() {
            if (faultTypeSelect.value === 'slg') {
                ngrSection.classList.remove('hidden-section');
                ngrSection.classList.add('visible-section');
            } else {
                ngrSection.classList.add('hidden-section');
                ngrSection.classList.remove('visible-section');
            }
        }

        function updateImpedance() {
            const selectedValue = conductorSelect.value;
            if (selectedValue === 'custom') {
                lineRInput.readOnly = false;
                lineXInput.readOnly = false;
            } else {
                const impedance = conductorData[selectedValue];
                lineRInput.value = impedance.r;
                lineXInput.value = impedance.x;
                lineRInput.readOnly = true;
                lineXInput.readOnly = true;
            }
            toggleNgrInput(); // Panggil juga di sini untuk handle load awal
        }

        faultTypeSelect.addEventListener('change', toggleNgrInput);
        conductorSelect.addEventListener('change', updateImpedance);
        calculateBtn.addEventListener('click', calculateDistance);
        document.addEventListener('DOMContentLoaded', updateImpedance);

        function calculateDistance() {
            // --- Ambil nilai input dari user ---
            const faultType = faultTypeSelect.value;
            const selectedTrafo = document.getElementById('trafoCapacity').value;
            const sourceImpedance = trafoData[selectedTrafo];
            const R_s = sourceImpedance.r;
            const X_s = sourceImpedance.x;

            const R_NGR = parseFloat(document.getElementById('ngrValue').value) || 0;
            const I_r = parseFloat(document.getElementById('faultCurrentR').value) || 0;
            const I_s = parseFloat(document.getElementById('faultCurrentS').value) || 0;
            const I_t = parseFloat(document.getElementById('faultCurrentT').value) || 0;
            
            const V_LL = parseFloat(document.getElementById('voltage').value);
            const r_l_base = parseFloat(lineRInput.value);
            const x_l_base = parseFloat(lineXInput.value);

            let I_fault = 0, basisText = '';
            switch(faultType) {
                case 'slg': case 'll':
                    I_fault = Math.max(I_r, I_s, I_t);
                    basisText = `*) Berdasarkan arus fasa tertinggi: ${I_fault.toFixed(2)} A`;
                    break;
                case '3p':
                    I_fault = (I_r + I_s + I_t) / 3;
                    basisText = `*) Berdasarkan arus fasa rata-rata: ${I_fault.toFixed(2)} A`;
                    break;
            }

            if (isNaN(V_LL) || isNaN(r_l_base) || isNaN(x_l_base)) {
                showError("Pastikan parameter jaringan (Tegangan, Konduktor) valid."); return;
            }
            if (I_fault <= 0) {
                 showError("Arus gangguan yang dihitung harus lebih besar dari nol."); return;
            }

            try {
                let effective_R_s = R_s;
                if (faultType === 'slg') {
                    effective_R_s += R_NGR;
                    basisText += ` (termasuk NGR ${R_NGR} Ω)`;
                }

                let r_l = r_l_base, x_l = x_l_base;
                const conductorType = conductorSelect.value;

                // Tambahkan impedansi jointing secara otomatis
                if (conductorType.startsWith('ug-al')) { // Kabel Tanah
                    const jointR = 0.2; 
                    const jointX = 0;
                    r_l += (jointR * 4); // 4 sambungan per km
                    x_l += (jointX * 4);
                } else if (conductorType.startsWith('aaac')) { // Saluran Udara
                    const jointR = 0.2; 
                    const jointX = 0;
                    r_l += (jointR * 1); // 1 sambungan per km
                    x_l += (jointX * 1);
                }

                const V_LN = (V_LL * 1000) / Math.sqrt(3);
                const Z_total_mag_sq = Math.pow(V_LN / I_fault, 2);
                
                const A = Math.pow(r_l, 2) + Math.pow(x_l, 2);
                const B = 2 * (effective_R_s * r_l + X_s * x_l);
                const C = Math.pow(effective_R_s, 2) + Math.pow(X_s, 2) - Z_total_mag_sq;
                
                const discriminant = Math.pow(B, 2) - 4 * A * C;

                if (discriminant < 0) {
                    showError("Parameter tidak valid. Arus gangguan mungkin terlalu tinggi untuk parameter jaringan yang diberikan."); return;
                }

                const distance = (-B + Math.sqrt(discriminant)) / (2 * A);

                if (distance < 0) {
                     showError("Hasil jarak negatif. Periksa kembali parameter dan arus gangguan."); return;
                }

                showSuccess(distance, basisText);

            } catch (e) {
                showError("Terjadi kesalahan matematis: " + e.message);
            }
        }

        function showSuccess(distance, basis) {
            distanceValueSpan.textContent = distance.toFixed(3);
            calculationBasisP.textContent = basis;
            resultDiv.classList.remove('hidden');
            resultSuccessDiv.classList.remove('hidden');
            resultErrorDiv.classList.add('hidden');
        }

        function showError(message) {
            errorMessageP.textContent = message;
            resultDiv.classList.remove('hidden');
            resultErrorDiv.classList.remove('hidden');
            resultSuccessDiv.classList.add('hidden');
        }
    </script>

</body>
</html>
