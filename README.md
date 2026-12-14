# Session-nightmode
Enables Nightmode for Session Groupchats by Deleting all new Messages in sessionweb so Admins can actually have a Timeout from Moderating and Go to sleep.


## How it works

1. Disable Screen Timeout on your device
2. Create Account on https://github.com/portbuster1337/session-web
3. Make it Admin in your Groupchats
4. Enable the Code by Pasting it into your Browser Adress bar
5. (Sometimes you need Type `javascript:' before if it autodeletes when pasting

The Script will now automatically delete all new Messages.

*This is tested on Chrome Browser on Android*

## Javascript Code

```

javascript:(()=>{
try{window.sessionAutoDelete?.stop?.()}catch(e){}

const sleep=ms=>new Promise(r=>setTimeout(r,500));
const valid=()=>[...document.querySelectorAll('.bubble')].filter(b=>
    b.querySelector('[data-testid="message-text"]') &&
    b.querySelector('.meta span')
);
const fingerprint=b=>
    b.querySelector('[data-testid="message-text"]').innerText.trim()+
    ' | '+b.querySelector('.meta span').innerText.trim();

const known=new Set(valid().map(fingerprint));
const queue=[];
let running=true;
let busy=false;

async function remove(fp){
    let b=valid().find(x=>fingerprint(x)===fp);
    if(!b)return;

    ['mousedown','mouseup','click'].forEach(type=>
        b.dispatchEvent(new MouseEvent(type,{
            bubbles:true,cancelable:true,view:window
        }))
    );

    await sleep(500);

    const br=b.getBoundingClientRect();
    let btns=[...document.querySelectorAll('button[aria-label="More"]')];
    let btn=btns.sort((a,c)=>
        Math.abs(a.getBoundingClientRect().y-br.y)-
        Math.abs(c.getBoundingClientRect().y-br.y)
    )[0];

    if(!btn || Math.abs(btn.getBoundingClientRect().y-br.y)>20)
        throw Error('Passender More-Button nicht gefunden');

    btn.scrollIntoView({block:'nearest'});
    await sleep(300);

    const r=btn.getBoundingClientRect();
    document.elementFromPoint(
        r.x+r.width/2,r.y+r.height/2
    )?.closest('button[aria-label="More"]')?.click();

    await sleep(400);

    const del=document.querySelector('[data-testid="menu-delete"]');
    if(!del)throw Error('Delete-Menü nicht gefunden');
    del.click();

    await sleep(400);

    const confirm=document.querySelector('[data-testid="confirm-ok"]');
    if(!confirm)throw Error('Bestätigung nicht gefunden');
    confirm.click();
}

async function process(){
    if(busy||!running)return;
    busy=true;

    while(queue.length&&running){
        const fp=queue.shift();
        try{
            await remove(fp);
            await sleep(800);
        }catch(e){
            running=false;
            observer.disconnect();
            clearInterval(timer);
            alert('AutoDelete gestoppt:\n'+e.message);
        }
    }
    busy=false;
}

function scan(){
    for(const b of valid()){
        const fp=fingerprint(b);
        if(known.has(fp))continue;
        known.add(fp);
        queue.push(fp);
    }
    process();
}

const observer=new MutationObserver(scan);
observer.observe(document.body,{childList:true,subtree:true});
const timer=setInterval(scan,1500);

window.sessionAutoDelete={
    stop(){
        running=false;
        observer.disconnect();
        clearInterval(timer);
        queue.length=0;
        alert('AutoDelete gestoppt.');
    }
};

alert('AutoDelete Version 3 gestartet!\n'+
      'Bekannte Nachrichten: '+known.size+
      '\nNur neue Nachrichten werden verarbeitet.');
})();
```

Report any Issues in Issues Tab.
