# a
Fat
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>減脂增肌挑戰賽排名系統</title>

<style>
    body{
        font-family: "Microsoft JhengHei", sans-serif;
        background:#f5f7fa;
        padding:20px;
        max-width:1400px;
        margin:auto;
    }

    h1{
        text-align:center;
        color:#2c3e50;
    }

    .card{
        background:white;
        padding:20px;
        border-radius:12px;
        box-shadow:0 2px 8px rgba(0,0,0,0.1);
        margin-bottom:20px;
    }

    table{
        width:100%;
        border-collapse:collapse;
        margin-top:15px;
    }

    th,td{
        border:1px solid #ddd;
        padding:8px;
        text-align:center;
    }

    th{
        background:#3498db;
        color:white;
    }

    input{
        width:90px;
        padding:5px;
    }

    .nameInput{
        width:140px;
    }

    button{
        background:#27ae60;
        color:white;
        border:none;
        padding:10px 18px;
        border-radius:8px;
        cursor:pointer;
        margin:5px;
    }

    button:hover{
        background:#219150;
    }

    .rank1{
        background:#ffe082;
        font-weight:bold;
    }

    .rank2{
        background:#e0e0e0;
    }

    .rank3{
        background:#ffcc80;
    }
</style>
</head>
<body>

<h1>🏆 減脂增肌挑戰賽排名系統</h1>

<div class="card">
    <button onclick="addParticipant()">新增參賽者</button>
    <button onclick="calculateRanking()">計算排名</button>

    <table id="inputTable">
        <thead>
            <tr>
                <th>姓名</th>

                <th>賽前體脂率%</th>
                <th>賽後體脂率%</th>

                <th>賽前骨骼肌重</th>
                <th>賽後骨骼肌重</th>

                <th>賽前內臟脂肪</th>
                <th>賽後內臟脂肪</th>
            </tr>
        </thead>

        <tbody id="tbody">
        </tbody>
    </table>
</div>

<div class="card">
    <h2>比賽結果</h2>

    <table id="resultTable">
        <thead>
            <tr>
                <th>排名</th>
                <th>姓名</th>
                <th>體脂率得分</th>
                <th>骨骼肌重得分</th>
                <th>內臟脂肪得分</th>
                <th>總分</th>
            </tr>
        </thead>

        <tbody id="resultBody">
        </tbody>
    </table>
</div>

<script>

function addParticipant(){

    const row = document.createElement("tr");

    row.innerHTML = `
        <td><input class="nameInput"></td>

        <td><input type="number" step="0.1"></td>
        <td><input type="number" step="0.1"></td>

        <td><input type="number" step="0.1"></td>
        <td><input type="number" step="0.1"></td>

        <td><input type="number"></td>
        <td><input type="number"></td>
    `;

    document.getElementById("tbody").appendChild(row);
}

function calculateRanking(){

    const rows = document.querySelectorAll("#tbody tr");

    let results = [];

    rows.forEach(row=>{

        const inputs = row.querySelectorAll("input");

        const name = inputs[0].value || "未命名";

        const bfBefore = parseFloat(inputs[1].value);
        const bfAfter = parseFloat(inputs[2].value);

        const smmBefore = parseFloat(inputs[3].value);
        const smmAfter = parseFloat(inputs[4].value);

        const vfBefore = parseInt(inputs[5].value);
        const vfAfter = parseInt(inputs[6].value);

        if(
            isNaN(bfBefore) ||
            isNaN(bfAfter) ||
            isNaN(smmBefore) ||
            isNaN(smmAfter) ||
            isNaN(vfBefore) ||
            isNaN(vfAfter)
        ){
            return;
        }

        // 體脂率
        let bodyFatScore =
            Math.round((bfBefore - bfAfter) * 10);

        // 骨骼肌重
        let muscleScore =
            Math.round((smmAfter - smmBefore) * 10);

        // 內臟脂肪
        let visceralScore = 0;

        if(vfBefore > 4 || vfAfter > 4){

            const diff = vfBefore - vfAfter;

            visceralScore = diff * 2;
        }

        const total =
            bodyFatScore +
            muscleScore +
            visceralScore;

        results.push({
            name,
            bodyFatScore,
            muscleScore,
            visceralScore,
            total
        });

    });

    results.sort((a,b)=>b.total-a.total);

    const resultBody =
        document.getElementById("resultBody");

    resultBody.innerHTML = "";

    results.forEach((r,index)=>{

        const tr = document.createElement("tr");

        if(index===0) tr.classList.add("rank1");
        if(index===1) tr.classList.add("rank2");
        if(index===2) tr.classList.add("rank3");

        tr.innerHTML = `
            <td>${index+1}</td>
            <td>${r.name}</td>
            <td>${r.bodyFatScore}</td>
            <td>${r.muscleScore}</td>
            <td>${r.visceralScore}</td>
            <td><strong>${r.total}</strong></td>
        `;

        resultBody.appendChild(tr);

    });

}

for(let i=0;i<3;i++){
    addParticipant();
}

</script>

</body>
</html>
