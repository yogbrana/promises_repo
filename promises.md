const promise = new Promise((resolve,reject)=>{
const success = Math.random()>0.5
if(success){
resolve('vayo')
} else {
reject('vayena')
}
})
try{
const response = await promise
console.log(response)
} catch(err){
console.log(err)
}

//const site = 'https://dog.ceo/api/breeds/imagess/random'

// try {
// const response = await fetch('https://my-json-server.typicode.com/typicode/demo/posts', {
// method:'POST',
// body: JSON.stringify({
// id: 4,
// title: 'lol'
// }),
// headers: {
// 'Content-Type': 'application/json'
// }
// })
// if(!response.ok){
// throw new Error('vayena ')
// }

// const data = await response.json()
// console.log(data)

// } catch(err){
// console.log(err)
// }
