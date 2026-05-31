<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculus in Animal Husbandry: KK Cattle Growth Rate</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
</head>
<body class="bg-gray-50 text-gray-800 font-sans antialiased">

    <header class="bg-emerald-700 text-white py-6 px-4 shadow-md">
        <div class="max-w-5xl mx-auto flex flex-col md:flex-row justify-between items-center gap-4">
            <div>
                <span class="bg-emerald-600 text-xs font-semibold px-2.5 py-1 rounded-sm uppercase tracking-wider">SFH: Animal Husbandry Technology</span>
                <h1 class="text-2xl md:text-3xl font-bold mt-1">Applying Derivatives to Livestock Management</h1>
            </div>
            <div class="text-right text-sm border-l-2 border-emerald-500 pl-4">
                <p class="font-medium text-emerald-200">Scenario: Growth Rate of Kedah-Kelantan Cattle</p>
                <p class="italic text-xs text-emerald-100">Location Context: Peninsular Malaysia</p>
            </div>
        </div>
    </header>

    <main class="max-w-5xl mx-auto p-4 md:p-6 grid grid-cols-1 lg:grid-cols-3 gap-6">
        
        <div class="lg:col-span-1 space-y-6">
            
            <section class="bg-white p-5 rounded-xl shadow-xs border border-gray-100">
                <h2 class="text-lg font-bold text-emerald-800 mb-2 border-b pb-2 border-gray-100">The Bioscience Problem</h2>
                <p class="text-sm text-gray-600 leading-relaxed mb-3">
                    In beef production, understanding the <strong>Average Daily Gain (ADG)</strong> is critical for profitability. Cattle grow rapidly initially, but their growth rate peaks and then slows down as they approach mature weight. 
                </p>
                <p class="text-sm text-gray-600 leading-relaxed">
                    By calculating the <strong>derivative $f'(x)$</strong> of the weight function, farmers can pinpoint exactly when growth efficiency drops, signaling the optimal, most cost-effective time for market slaughter.
                </p>
            </section>

            <section class="bg-white p-5 rounded-xl shadow-xs border border-gray-100">
                <h2 class="text-lg font-bold text-emerald-800 mb-2 border-b pb-2 border-gray-100">Mathematical Model</h2>
                <p class="text-xs text-gray-500 mb-4">Based on Sigmoidal Growth curves typical for Malaysian KK Cattle.</p>
                
                <div class="space-y-4 text-sm">
                    <div class="bg-emerald-50 p-3 rounded-lg">
                        <span class="block text-xs font-semibold text-emerald-700 uppercase">Weight Function $f(x)$</span>
                        <div class="font-mono text-center my-2 text-base font-bold text-gray-800">
                            $f(x) = \frac{300}{1 + 9e^{-0.15x}}$
                        </div>
                        <p class="text-xs text-gray-600 mt-1">Yields total mass in kg where $x$ = age in months.</p>
                    </div>

                    <div class="bg-amber-50 p-3 rounded-lg">
                        <span class="block text-xs font-semibold text-amber-700 uppercase">Growth Rate Derivative $f'(x)$</span>
                        <div class="font-mono text-center my-2 text-base font-bold text-gray-800">
                            $f'(x) = \frac{405e^{-0.15x}}{(1 + 9e^{-0.15x})^2}$
                        </div>
                        <p class="text-xs text-gray-600 mt-1">Calculates the instantaneous weight gain rate (kg/month) at month $x$.</p>
                    </div>
                </div>
            </section>

            <section class="bg-gray-100 p-4 rounded-xl border border-gray-200">
                <h3 class="text-xs font-bold uppercase text-gray-600 tracking-wider mb-1">Data Context & Sources</h3>
                <p class="text-xs text-gray-500 leading-tight">
                    Parameters adjusted to mimic real biological parameters of indigenous Kedah-Kelantan cattle as published in the <em>Malaysian Journal of Animal Science (MJAS)</em> and MARDI research frameworks ("Growth performance of indigenous Kedah-Kelantan beef cattle").
                </p>
            </section>
        </div>

        <div class="lg:col-span-2 space-y-6">
            
            <div class="bg-white p-5 rounded-xl shadow-xs border border-gray-100">
                <div class="flex justify-between items-center mb-4">
                    <div>
                        <h2 class="text-xl font-bold text-gray-800">Kedah-Kelantan Growth Curve</h2>
                        <p class="text-xs text-gray-500">Click anywhere inside the chart plot area to evaluate the derivative at that age.</p>
                    </div>
                    <span class="hidden md:inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium bg-blue-100 text-blue-800">
                      Interactive Chart
                    </span>
                </div>
                
                <div class="relative min-h-[320px] w-full bg-linear-to-b from-gray-50 to-white p-2 rounded-lg border border-dashed border-gray-200">
                    <canvas id="growthChart"></canvas>
                </div>
            </div>

            <div id="inspector-panel" class="bg-linear-to-r from-slate-800 to-slate-900 text-white p-6 rounded-xl shadow-md transition-all duration-300 transform border-l-4 border-amber-500">
                <div id="prompt-message" class="text-center py-4">
                    <p class="text-amber-400 font-medium animate-pulse">💡 Click on a data point on the graph above to compute the biological rate of change!</p>
                </div>
                
                <div id="analysis-result" class="hidden">
                    <div class="flex flex-wrap justify-between items-center gap-2 border-b border-slate-700 pb-3 mb-4">
                        <h3 class="text-lg font-bold text-amber-400 flex items-center gap-2">
                            <span>Analysis for Animal Age:</span>
                            <span id="res-age" class="text-white bg-slate-700 px-3 py-0.5 rounded-md font-mono text-xl">0</span> 
                            <span class="text-xs font-normal text-slate-300">Months</span>
                        </h3>
                        <span class="text-xs bg-emerald-500/20 text-emerald-400 px-2.5 py-1 rounded-full font-mono">Calculus Evaluated Successfully</span>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mb-4">
                        <div class="bg-slate-800/60 p-3 rounded-lg border border-slate-700">
                            <span class="text-xs text-slate-400 block uppercase">Total Estimated Mass $f(x)$</span>
                            <p class="text-2xl font-bold font-mono text-white mt-1"><span id="res-weight">0.0</span> <span class="text-sm font-normal text-slate-400">kg</span></p>
                        </div>
                        <div class="bg-slate-800/60 p-3 rounded-lg border border-slate-700">
                            <span class="text-xs text-amber-400 block uppercase font-semibold">Growth Speed Derivative $f'(x)$</span>
                            <p class="text-2xl font-bold font-mono text-amber-400 mt-1"><span id="res-rate">0.0</span> <span class="text-sm font-normal text-slate-400">kg / month</span></p>
                        </div>
                    </div>

                    <div class="bg-slate-800 p-4 rounded-lg border-l-2 border-emerald-400">
                        <span class="text-xs font-bold tracking-wider text-emerald-400 block uppercase mb-1">Husbandry & Management Insight:</span>
                        <p id="res-insight" class="text-sm text-slate-200 leading-relaxed italic">
                            Select a point to see biological assessment.
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </main>

    <footer class="text-center py-8 text-xs text-gray-400 border-t border-gray-200 mt-12">
        Animal Husbandry Technology Web Module Demo • Powered by Chart.js & Calculus Principles
    </footer>

    <script>
        // 1. Math Evaluation Functions
        function getWeight(x) {
            // f(x) = 300 / (1 + 9 * e^(-0.15 * x))
            return 300 / (1 + 9 * Math.exp(-0.15 * x));
        }

        function getGrowthRate(x) {
            // f'(x) = (405 * e^(-0.15 * x)) / (1 + 9 * e^(-0.15 * x))^2
            const numerator = 405 * Math.exp(-0.15 * x);
            const denominator = Math.pow(1 + 9 * Math.exp(-0.15 * x), 2);
            return numerator / denominator;
        }

        // 2. Generate Dataset for the Chart (0 to 36 months of age)
        const ageLabels = [];
        const weightData = [];
        const rateData = [];

        for (let x = 0; x <= 36; x++) {
            ageLabels.push(x);
            weightData.push(parseFloat(getWeight(x).toFixed(2)));
            rateData.push(parseFloat(getGrowthRate(x).toFixed(2)));
        }

        // 3. Initialize and Configure Chart.js
        const ctx = document.getElementById('growthChart').getContext('2d');
        const growthChart = new Chart(ctx, {
            type: 'line',
            data: {
                labels: ageLabels,
                datasets: [
                    {
                        label: 'Total Weight f(x) [kg]',
                        data: weightData,
                        borderColor: '#047857', // emerald-700
                        backgroundColor: 'rgba(4, 120, 87, 0.05)',
                        borderWidth: 3,
                        yAxisID: 'yWeight',
                        tension: 0.2,
                        pointRadius: 2,
                        pointHoverRadius: 6
                    },
                    {
                        label: "Growth Rate f'(x) [kg/month]",
                        data: rateData,
                        borderColor: '#d97706', // amber-600
                        backgroundColor: 'transparent',
                        borderWidth: 2,
                        borderDash: [5, 5],
                        yAxisID: 'yRate',
                        tension: 0.2,
                        pointRadius: 0 // Keep line smooth without heavy cluttering
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                animation: {
                    duration: 2000,
                    easing: 'easeOutQuart'
                },
                interaction: {
                    mode: 'index',
                    intersect: false,
                },
                plugins: {
                    legend: {
                        position: 'top',
                        labels: { boxWidth: 20, font: { size: 12 } }
                    }
                },
                scales: {
                    x: {
                        title: { display: true, text: 'Animal Age (Months)', font: { weight: 'bold' } },
                        grid: { display: false }
                    },
                    yWeight: {
                        type: 'linear',
                        display: true,
                        position: 'left',
                        title: { display: true, text: 'Total Mass (kg)', font: { weight: 'bold', color: '#047857' } },
                        min: 0,
                        max: 350
                    },
                    yRate: {
                        type: 'linear',
                        display: true,
                        position: 'right',
                        title: { display: true, text: 'Rate of Change (kg/Month)', font: { weight: 'bold', color: '#d97706' } },
                        min: 0,
                        max: 20,
                        grid: { drawOnChartArea: false } // Avoid grid lines overlapping
                    }
                },
                // Handle click events to activate math derivative outputs
                onClick: (e) => {
                    const points = growthChart.getElementsAtEventForMode(e, 'index', { intersect: false }, true);
                    if (points.length > 0) {
                        const index = points[0].index;
                        const targetAge = ageLabels[index];
                        updateAnalysisPanel(targetAge);
                    }
                }
            }
        });

        // 4. Interactive Logic & Layman Explanations
        function updateAnalysisPanel(age) {
            const weight = getWeight(age);
            const rate = getGrowthRate(age);
            const adg = (rate / 30.4).toFixed(3); // Conversion calculation to daily weight gain metric

            // Generate contextual industry insights based on calculations
            let insight = "";
            if (age < 8) {
                insight = `The calf is in its early rapid growth cycle. The current derivative is high at ${rate.toFixed(1)} kg/month (~${adg} kg/day). The biological systems are highly efficient at converting tropical forage and starters into skeletal muscle right now. Keep feed quality high.`;
            } else if (age >= 8 && age <= 16) {
                insight = `The animal has reached its Inflection Point (roughly 14-15 months). The derivative graph has hit its peak. Growth efficiency is at its highest maximum velocity right now. This is your optimum resource window!`;
            } else if (age > 16 && age <= 24) {
                insight = `The growth derivative is visibly decreasing (${rate.toFixed(1)} kg/month). The animal is still gaining mass, but at a diminishing return rate. It is transforming mostly into fat tissue storage rather than lean bone/muscle structure.`;
            } else {
                insight = `The growth rate has dropped significantly to just ${rate.toFixed(1)} kg/month (~${adg} kg/day). The cattle has nearly plateaued near its mature mass ceiling of ~300kg. Continuing to provide high-cost feed concentrates beyond this point causes economic losses. Highly recommended market/slaughter threshold.`;
            }

            // Manipulate HTML Elements
            document.getElementById('prompt-message').classList.add('hidden');
            document.getElementById('analysis-result').classList.remove('hidden');
            
            document.getElementById('res-age').innerText = age;
            document.getElementById('res-weight').innerText = weight.toFixed(1);
            document.getElementById('res-rate').innerText = rate.toFixed(2);
            document.getElementById('res-insight').innerHTML = insight + `<br><br><strong class="text-white">Husbandry Metric Equivalent:</strong> This equates to an Average Daily Gain (ADG) of roughly <span class="text-amber-400 font-mono">${adg} kg/day</span> at this explicit cross section of time.`;
        }
    </script>
</body>
</html>
