Welcome to the Ecomerce wiki!
https://drive.google.com/drive/folders/1dYuqNtMlGr6iGJtjBhzaMneMCFIOoARG?usp=sharing


const redux = require('redux')



const BUY_CAKE="BUY_CAKE"
const BUY_ICECREM="BUY_ICE_CREAME"

function buyCake(){
    return{
        type:BUY_CAKE
        
    }
}

function buyIce(){
    return{
        type:BUY_ICECREM        
    }
}

const initialState={
    numberofCAkes:10,
    numberofICE:10
}

const reducer =(state=initialState,action)=>{
    switch(action.type){
        case BUY_CAKE:return{
            ...state,
            numberofCAkes: state.numberofCAkes-1            
        }
        case BUY_ICECREM:return{
            ...state,
            numberofICE:state.numberofICE-1
        }

        default: return state
    }
}

const store=redux.createStore(reducer)
const unsubcribe=store.subscribe(()=>console.log('update state',store.getState()))
console.log('initial State',store.getState())
store.dispatch(buyCake())
store.dispatch(buyCake())
store.dispatch(buyIce())
unsubcribe()