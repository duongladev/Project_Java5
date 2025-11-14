<script setup>
import { ref } from 'vue';

    const dienThoais = ref([
        {id: 1, ten: 'iphone', hang: 'iphone', dungLuong: '512gb', gia: 10000},
        {id: 2, ten: 'iphone', hang: 'iphone', dungLuong: '512gb', gia: 10000},
        {id: 3, ten: 'iphone', hang: 'iphone', dungLuong: '512gb', gia: 10000},
        {id: 4, ten: 'iphone', hang: 'iphone', dungLuong: '512gb', gia: 10000},
        {id: 5, ten: 'iphone', hang: 'iphone', dungLuong: '512gb', gia: 10000},
    ])

    const newDienThoai = ref({
        id: null,
        ten: '',
        hang: '',
        dungLuong: '',
        gia: null,
    })

    const addDienThoai = ()=>{
        if(newDienThoai.value.id>0
            && newDienThoai.value.ten
            && newDienThoai.value.hang
            && newDienThoai.value.dungLuong
            && newDienThoai.value.gia>0
        ){
            dienThoais.value.push({
                id: newDienThoai.value.id,
                ten: newDienThoai.value.ten,
                hang: newDienThoai.value.hang,
                dungLuong: newDienThoai.value.dungLuong,
                gia: newDienThoai.value.gia,
            })
            newDienThoai.value.id = null;
            newDienThoai.value.ten = '';
            newDienThoai.value.hang = '';
            newDienThoai.value.dungLuong = '';
            newDienThoai.value.gia = null;
        }
    }

    const Delete =(index)=>{
        dienThoais.value.splice(index, 1);
    }
</script>

<template>
    <div>
        <h3>Them Dien Thoai</h3>
        <form class="container" @submit.prevent="addDienThoai()">
            <div class="form-group">
                <label for="id">Id:</label>
                <input type="text" v-model="newDienThoai.id" class="control-group" required></input>
            </div>
            <div class="form-group">
                <label for="ten">Ten:</label>
                <input type="text" v-model="newDienThoai.ten" class="control-group" required></input>
            </div>
            <div class="form-group">
                <label for="hang">Hang:</label>
                <select v-model="newDienThoai.hang" class="control-group" required>
                    <option>samsum</option>
                    <option>iphone</option>
                    <option>oppo</option>
                </select>
            </div>
            <div class="form-group">
                <label for="dungLuong">Dung luong:</label>
                <input type="text" v-model="newDienThoai.dungLuong" class="control-group" required></input>
            </div>
            <div class="form-group">
                <label for="gia">Gia:</label>
                <input type="text" v-model="newDienThoai.gia" class="control-group" required></input>
            </div>
            <button type="submit">Submit</button>
        </form>
    </div>
    <div>
        <h3>Danh Sach Dien Thoai</h3>
        <table class="container table">
            <thead>
                <tr>
                    <th>Id:</th>
                    <th>Ten:</th>
                    <th>Hang:</th>
                    <th>Dung luong:</th>
                    <th>Gia:</th>
                </tr>
            </thead>
            <tbody v-for="(dienThoai, index) in dienThoais">
                <tr>
                    <td>{{ dienThoai.id }}</td>
                    <td>{{ dienThoai.ten }}</td>
                    <td>{{ dienThoai.hang }}</td>
                    <td>{{ dienThoai.dungLuong }}</td>
                    <td>{{ dienThoai.gia }}</td>
                    <td>
                        <button class="btn btn-danger" @click="Delete()">Delete</button>
                    </td>
                </tr>
            </tbody>
        </table>
    </div>
</template>