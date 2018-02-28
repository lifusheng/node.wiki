
<!--输入框组件-->
<template>
    <div class="select-input-wrap" id="lobby">
        <div data-v-b21c3f42="" class="tab-slider" >
            <table data-v-b21c3f42="">
                <tr data-v-b21c3f42="" ref="sliderWrap">
                <td data-v-524d06ef="" class="tab-slider-0" data-v-b21c3f42="" v-for="(item, index) in dataList"
                    :class="{'active':sIndex==index}" @click="changeDom(index,$event)"
                    ref="menuItem"
                >
                    <!--:ref="'menuItem'+index"-->
                    <i data-v-524d06ef="" class="iconfont icon-lottery-0"></i>
                     {{item.tit}}
        </td>
            </tr>
                <tr data-v-b21c3f42="" ref='underscore' class="underscore" style="width: 68px; left: 0px;"></tr>
            </table>
        </div>
    </div>
</template>
<style lang="scss" rel="stylesheet/scss">
    .tab-slider {
        height: 1.3rem;
        -webkit-box-shadow: 0 0.02rem 0.04rem rgba(0,0,0,.2);
        box-shadow: 0 0.02rem 0.04rem rgba(0,0,0,.2);
        padding: 0;
        position: absolute;
        top: .88rem;
        left: 0;
    }
    .tab-slider[data-v-b21c3f42] {
        height: 1.8rem;
        overflow-x: auto;
        background-color: #fff;
        width: 100%;
        z-index: 2;
        position: relative;
    }
    .tab-slider table[data-v-b21c3f42] {
        position: relative;
    }
    table {
        border-collapse: collapse;
        border-spacing: 0;
    }
     .tab-slider td.active, #lobby .tab-slider td.active i {
        color: #ec0909;
    }
    .tab-slider td {
        height: 1.3rem;
        line-height: .5rem;
        text-align: center;
        padding: .2rem .4rem 0;
        position: relative;
        white-space: nowrap;
    }
    .tab-slider td i {
        height: .46rem;
        width: .46rem;
        display: block;
        margin: 0 auto;
        font-size: .5rem;
        color: #a8a8a8;
    }
    td.active[data-v-524d06ef] {
        color: #ec0909;
    }
    .tab-slider table tr.underscore {
        background-color: #ec0909;
    }
    .tab-slider table tr.underscore[data-v-b21c3f42] {
        position: absolute;
        height: 2px;
        width: 1rem;
        background-color: #ec0909;
        left: 1rem;
        bottom: 0;
        -webkit-transition: all .5s;
        transition: all .5s;
    }
</style>
<script>
    export default{
        name: 'oInput',
        data() {
            return {
                selectStatus:false,
                sIndex:0,
                dataList:[
                    {'ico':'',tit:'热门'},
                    {'ico':'',tit:'热门'},
                    {'ico':'',tit:'热门'},
                    {'ico':'',tit:'热门'},
                    {'ico':'',tit:'热门'},
                    {'ico':'',tit:'热门'},
                    {'ico':'',tit:'热门'},
                    {'ico':'',tit:'热门'},
                    {'ico':'',tit:'热门'},
                ]
            };
        },
        props:['holder'],
        created(){
            $loading.hide();
        },
        watch:{
//            sIndex(c,o){
//                this.f();
//            }
        },
        mounted () {
            this.init();
        } ,
        methods:{
            init(){
                let el=this.$refs.sliderWrap.querySelector('.active');
                let w=el.offsetWidth;
                this.$refs.underscore.style.width= w+ "px";
            },
            f(){
                let el=this.$refs.sliderWrap.querySelector('.active');
                let w=el.offsetWidth;
                let l=el.offsetLeft;
                let txt=el.innerText;
//                alert(444);
//                console.log(w,l,txt)
                this.$refs.underscore.style.width= w+ "px";
                this.$refs.underscore.style.left= w+l+ "px";
//                console.log(el.innerHTML,w)
            },
            changeDom(i,$event){
                this.sIndex=i;
                let el1=this.$refs['menuItem']
                console.log(i,el1[i].offsetLeft,333)
                let el=$event.currentTarget;
                let w=el.offsetWidth;
                let l=el.offsetLeft;
                this.$refs.underscore.style.width= w+ "px";
                this.$refs.underscore.style.left= l+ "px";
//                this.f();
//                console.log($event,$event.currentTarget)
//                console.log(w,l,el1.style.left)
            }
        }
    }
</script>

***
