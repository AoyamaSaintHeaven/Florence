--// ============================================================
--// WINDSTYLE — full library (with StylePicker + SubPage)
--// ============================================================
local TweenService     = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local Workspace        = game:GetService("Workspace")

local T = {
    Bg=Color3.fromRGB(16,16,16), Top=Color3.fromRGB(22,22,22), Side=Color3.fromRGB(18,18,18),
    Card=Color3.fromRGB(28,28,30), CardSel=Color3.fromRGB(30,30,32), Stroke=Color3.fromRGB(46,46,50),
    Text=Color3.fromRGB(245,245,245), Sub=Color3.fromRGB(150,150,158), Off=Color3.fromRGB(58,58,68),
    Accent=Color3.fromRGB(48,255,106), OnAcc=Color3.fromRGB(16,16,16),
}
local OPEN_INFO  = TweenInfo.new(.28,Enum.EasingStyle.Back,Enum.EasingDirection.Out)
local CLOSE_INFO = TweenInfo.new(.2,Enum.EasingStyle.Quad,Enum.EasingDirection.In)
local FAST       = TweenInfo.new(.15,Enum.EasingStyle.Quad,Enum.EasingDirection.Out)

local function new(c,p,parent) local o=Instance.new(c) for k,v in pairs(p) do o[k]=v end if parent then o.Parent=parent end return o end
local function round(p,r) return new("UICorner",{CornerRadius=UDim.new(0,r)},p) end
local function stroke(p,c) return new("UIStroke",{Color=c or T.Stroke,Thickness=1,ApplyStrokeMode=Enum.ApplyStrokeMode.Border},p) end
local function tween(o,i,g) local t=TweenService:Create(o,i,g) t:Play() return t end
local Connections = {}
local function bind(sig,fn) local c=sig:Connect(fn); table.insert(Connections,c); return c end
local function label(p,t,s,c,f) return new("TextLabel",{BackgroundTransparency=1,Text=t,TextSize=s,TextColor3=c,Font=f or Enum.Font.GothamMedium,TextXAlignment=Enum.TextXAlignment.Left},p) end
local function makeDraggable(h,t)
    local dragging,moved,ds,sp = false,false,nil,nil
    h.InputBegan:Connect(function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then
            dragging,moved=true,false; ds,sp=input.Position,t.Position
        end
    end)
    bind(UserInputService.InputEnded,function(input)
        if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then dragging=false end
    end)
    bind(UserInputService.InputChanged,function(input)
        if not dragging then return end
        if input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch then
            local d=input.Position-ds; if d.Magnitude>6 then moved=true end
            if moved then t.Position=UDim2.new(sp.X.Scale,sp.X.Offset+d.X,sp.Y.Scale,sp.Y.Offset+d.Y) end
        end
    end)
    return function() return moved end -- true when the last press was a drag, which must not count as a click
end

local WindStyle = {}
local AURA = { Enabled=true, Style="Matrix Rain", Color=Color3.fromRGB(48,255,106), Intensity=.7 }
local AURA_COLORS = { Green=Color3.fromRGB(48,255,106),Violet=Color3.fromRGB(130,90,255),Blood=Color3.fromRGB(255,45,45),Ice=Color3.fromRGB(40,200,255),Pink=Color3.fromRGB(255,90,200),White=Color3.fromRGB(255,255,255) }
local WIN_AURA = { Enabled=true, Style="Matrix Rain", Color=Color3.fromRGB(48,255,106), Intensity=.7, Shape="rect" }
local AURA_STYLE_NAMES = { "Halo","Rune Ring","Flame","Lightning","Smoke","Sonar Rings","Orbiting Orbs","Glitch","Sparkles","Aurora","Blood Drip","Matrix Rain","Fireflies","Frost","Sunburst","Embers","Shadow","Comet Trail","Gravity Pull" }
local STYLE_DEFS = {}
local function defStyle(n,b,u) STYLE_DEFS[n]={build=b,update=u} end
local function rnd(a,b) return a+math.random()*(b-a) end
local function rectPt(th,hw,hh) local cs,sn=math.cos(th),math.sin(th); local k=1/math.max(math.abs(cs)/hw,math.abs(sn)/hh); return cs*k,sn*k end
local function frameAt(p,size,color,tr,corner) local f=new("Frame",{AnchorPoint=Vector2.new(.5,.5),Size=size,BackgroundColor3=color,BackgroundTransparency=tr,BorderSizePixel=0,ZIndex=1,Visible=false},p); if corner then round(f,corner) end return f end
local function put(f,x,y) f.Position=UDim2.fromOffset(x,y) end
local function circleMaker(size,color) return function(p) return frameAt(p,size,color,1,999) end end
local function edgePoint(w,h,pad)
    local s=math.random(4)
    if s==1 then return rnd(-w/2,w/2),-h/2-pad,0,-1 end
    if s==2 then return rnd(-w/2,w/2),h/2+pad,0,1 end
    if s==3 then return -w/2-pad,rnd(-h/2,h/2),-1,0 end
    return w/2+pad,rnd(-h/2,h/2),1,0
end
local function makeEmitter(parent,count,spec,make)
    local em={spec=spec,list={},acc=0}
    for i=1,count do em.list[i]={f=make(parent),age=0,life=0} end
    return em
end
local function runEmitter(em,c)
    local spec=em.spec; em.acc=math.min(em.acc+c.dt*spec.rate,2)
    for _,p in ipairs(em.list) do
        if p.age>=p.life then
            p.f.Visible=false
            if em.acc>=1 then em.acc-=1; p.age=0; p.life=spec.life(); spec.spawn(p,c); p.f.Visible=true end
        end
        if p.age<p.life then p.age+=c.dt; spec.step(p,math.min(p.age/p.life,1),c) end
    end
end
local function emitBuild(count,spec,make) return function(b) return {em=makeEmitter(b,count,spec,make)} end end
local function emitUpdate(st,c) runEmitter(st.em,c) end

defStyle("Halo",function(b)
    local fr=frameAt(b,UDim2.fromOffset(0,0),Color3.new(),1,30); fr.Visible=true
    local s=new("UIStroke",{Thickness=8,Transparency=.6,ApplyStrokeMode=Enum.ApplyStrokeMode.Border},fr)
    return {fr=fr,s=s}
end,function(st,c) st.fr.Size=UDim2.fromOffset(c.w+16,c.h+16); st.s.Color=c.col; st.s.Transparency=1-c.amp*(.4+.3*c.pulse) end)
defStyle("Rune Ring",function(b,f)
    local st={b={},f={}}
    for i=1,12 do st.b[i]=frameAt(b,UDim2.fromOffset(5,5),Color3.new(),1); st.f[i]=frameAt(f,UDim2.fromOffset(5,5),Color3.new(),1) end
    return st
end,function(st,c)
    for i=1,12 do
        local ph=c.t*.9+(i-1)*(math.pi*2/12); local fr=math.sin(ph)>0
        local cur=fr and st.f[i] or st.b[i]; local oth=fr and st.b[i] or st.f[i]
        oth.Visible=false; cur.Visible=true; put(cur,c.ring(ph,16,12)); cur.Rotation=45+math.deg(ph)
        cur.BackgroundColor3=c.col; cur.BackgroundTransparency=1-c.amp*(fr and 1 or .45)
    end
end)
defStyle("Flame",function(b)
    local fr=frameAt(b,UDim2.fromOffset(0,0),Color3.fromRGB(255,122,28),1,30); fr.Visible=true
    local s=new("UIStroke",{Thickness=10,Transparency=.7,ApplyStrokeMode=Enum.ApplyStrokeMode.Border},fr)
    local em=makeEmitter(b,16,{
        rate=14,life=function() return rnd(.9,1.4) end,
        spawn=function(p,c) p.x=rnd(-c.w/2+4,c.w/2-4); p.y=-c.h/2; p.sw=rnd(-10,10); p.sz=rnd(4,8) end,
        step=function(p,k,c) local sz=p.sz*(1-k*.6); put(p.f,p.x+p.sw*k,p.y-26*k); p.f.Size=UDim2.fromOffset(sz,sz); p.f.BackgroundColor3=Color3.fromRGB(255,194,60):Lerp(Color3.fromRGB(180,20,10),k); p.f.BackgroundTransparency=1-c.amp*(1-k) end,
    },circleMaker(UDim2.fromOffset(4,4),Color3.new(1,1,1)))
    return {fr=fr,s=s,em=em}
end,function(st,c) st.fr.Size=UDim2.fromOffset(c.w+14,c.h+14); st.s.Transparency=1-c.amp*(.3+.35*math.random()); runEmitter(st.em,c) end)
defStyle("Lightning",emitBuild(10,{
    rate=9,life=function() return rnd(.12,.22) end,
    spawn=function(p,c) local x,y,nx=edgePoint(c.w,c.h,2); p.x,p.y=x,y; p.len=rnd(14,28); p.rot=rnd(-35,35)+(nx~=0 and 90 or 0) end,
    step=function(p,k,c) put(p.f,p.x,p.y); p.f.Size=UDim2.fromOffset(2,p.len); p.f.Rotation=p.rot; p.f.BackgroundColor3=c.col; p.f.BackgroundTransparency=1-c.amp*(1-k) end,
},function(p) return frameAt(p,UDim2.fromOffset(2,10),Color3.new(1,1,1),1) end),emitUpdate)
defStyle("Smoke",emitBuild(12,{
    rate=4,life=function() return rnd(1.6,2.4) end,
    spawn=function(p,c) p.x=rnd(-c.w/2,c.w/2)*.9; p.y=rnd(-c.h/2,0); p.dx=rnd(-14,14); p.s0=rnd(18,28) end,
    step=function(p,k,c) local s=p.s0*(.6+1.2*k); put(p.f,p.x+p.dx*k,p.y-40*k); p.f.Size=UDim2.fromOffset(s,s); p.f.BackgroundColor3=c.col; p.f.BackgroundTransparency=1-c.amp*.35*(1-k) end,
},circleMaker(UDim2.fromOffset(4,4),Color3.new(1,1,1))),emitUpdate)
defStyle("Sonar Rings",emitBuild(6,{
    rate=1.4,life=function() return rnd(1.5,1.9) end,
    spawn=function(p,c) end,
    step=function(p,k,c) local s=1+1.4*k; put(p.f,0,0); p.f.Size=UDim2.fromOffset(c.w*s,c.h*s); p.f.BackgroundTransparency=1; local st=p.f:FindFirstChildOfClass("UIStroke"); if st then st.Color=c.col; st.Transparency=1-c.amp*.7*(1-k) end end,
},function(p) local f=frameAt(p,UDim2.fromOffset(4,4),Color3.new(1,1,1),1,999); new("UIStroke",{Thickness=2},f); return f end),emitUpdate)
defStyle("Orbiting Orbs",function(b,f)
    local st={b={},f={}}
    for i=1,3 do st.b[i]=frameAt(b,UDim2.fromOffset(8,8),Color3.new(1,1,1),1,999); st.f[i]=frameAt(f,UDim2.fromOffset(8,8),Color3.new(1,1,1),1,999) end
    return st
end,function(st,c)
    for i=1,3 do
        local ph=c.t*1.8+(i-1)*(math.pi*2/3); local fr=math.sin(ph)>0
        local cur=fr and st.f[i] or st.b[i]; local oth=fr and st.b[i] or st.f[i]
        oth.Visible=false; cur.Visible=true; put(cur,c.ring(ph,30,18)); local sz=fr and 10 or 6
        cur.Size=UDim2.fromOffset(sz,sz); cur.BackgroundColor3=c.col; cur.BackgroundTransparency=1-c.amp*(fr and 1 or .6)
    end
end)
defStyle("Glitch",function(b)
    local a=frameAt(b,UDim2.fromOffset(0,0),Color3.new(1,1,1),1,22); local c=frameAt(b,UDim2.fromOffset(0,0),Color3.new(1,1,1),1,22)
    a.Visible=true; c.Visible=true
    local sa=new("UIStroke",{Thickness=2,ApplyStrokeMode=Enum.ApplyStrokeMode.Border},a)
    local sc=new("UIStroke",{Thickness=2,ApplyStrokeMode=Enum.ApplyStrokeMode.Border,Color=Color3.fromRGB(255,59,210)},c)
    local line=frameAt(b,UDim2.fromOffset(0,2),Color3.new(1,1,1),1); line.Visible=true
    return {a=a,b=c,sa=sa,sb=sc,line=line,jx=0,jy=0}
end,function(st,c)
    if math.random()<.08 then st.jx=rnd(-4,4); st.jy=rnd(-2,2) else st.jx=st.jx*.6; st.jy=st.jy*.6 end
    st.a.Size=UDim2.fromOffset(c.w+10,c.h+10); st.a.Position=UDim2.fromOffset(st.jx,st.jy)
    st.b.Size=UDim2.fromOffset(c.w+10,c.h+10); st.b.Position=UDim2.fromOffset(-st.jx,-st.jy)
    st.sa.Color=c.col; st.sa.Transparency=1-c.amp*.9; st.sb.Transparency=1-c.amp*.6
    st.line.Size=UDim2.fromOffset(c.w+24,2); put(st.line,0,-c.h/2+((c.t*.9)%1)*c.h); st.line.BackgroundTransparency=1-c.amp*.25
end)
defStyle("Sparkles",emitBuild(10,{
    rate=7,life=function() return rnd(.8,1.4) end,
    spawn=function(p,c) local th=rnd(0,math.pi*2); p.x,p.y=c.ring(th,rnd(10,36),rnd(8,24)) end,
    step=function(p,k,c) local s=6*math.sin(k*math.pi); put(p.f,p.x,p.y); p.f.Size=UDim2.fromOffset(s,s); p.f.Rotation=45; p.f.BackgroundColor3=Color3.fromRGB(255,226,122); p.f.BackgroundTransparency=1-c.amp*math.sin(k*math.pi) end,
},function(p) return frameAt(p,UDim2.fromOffset(4,4),Color3.new(1,1,1),1) end),emitUpdate)
defStyle("Aurora",function(b)
    local cols={nil,Color3.fromRGB(40,200,255),Color3.fromRGB(130,90,255)}; local st={cols=cols}
    for i=1,3 do st[i]=frameAt(b,UDim2.fromOffset(0,0),Color3.new(1,1,1),1,999); st[i].Visible=true end
    return st
end,function(st,c)
    for i=1,3 do
        local f=st[i]; put(f,math.sin(c.t*.5+i*1.3)*c.w*.25,math.cos(c.t*.4+i*1.7)*c.h*.25)
        f.Size=UDim2.fromOffset(c.w*1.1,c.h*2.2); f.BackgroundColor3=(i==1) and c.col or st.cols[i]; f.BackgroundTransparency=1-c.amp*.3
    end
end)
defStyle("Blood Drip",function(b)
    local fr=frameAt(b,UDim2.fromOffset(0,0),Color3.new(),1,30); fr.Visible=true
    local s=new("UIStroke",{Thickness=8,Color=Color3.fromRGB(255,45,45),Transparency=.6,ApplyStrokeMode=Enum.ApplyStrokeMode.Border},fr)
    local em=makeEmitter(b,8,{
        rate=2.5,life=function() return rnd(.9,1.4) end,
        spawn=function(p,c) p.x=rnd(-c.w/2+8,c.w/2-8); p.y=c.h/2-4 end,
        step=function(p,k,c) put(p.f,p.x,p.y+40*k); p.f.BackgroundTransparency=.05+.95*k*k end,
    },function(p) return frameAt(p,UDim2.fromOffset(4,8),Color3.fromRGB(196,13,13),1,2) end)
    return {fr=fr,s=s,em=em}
end,function(st,c)
    local beat=math.min(math.max(0,math.sin(c.t*6))^6+.6*math.max(0,math.sin(c.t*6-1.1))^6,1)
    st.fr.Size=UDim2.fromOffset(c.w+16,c.h+16); st.s.Transparency=1-c.amp*(.25+.6*beat); runEmitter(st.em,c)
end)
defStyle("Matrix Rain",function(b)
    local chars={"ア","イ","ウ","エ","オ","カ","キ","ク","ケ","コ","サ","シ","ス","セ","ソ","0","1","2","3","4","5","6","7","8","9","A","B","C","D","E","F"}
    local em=makeEmitter(b,80,{
        rate=30,life=function() return rnd(1.4,2.2) end,
        spawn=function(p,c) p.f.Text=chars[math.random(#chars)]; p.th=rnd(0,math.pi*2); p.pad=rnd(18,36); p.fall=rnd(24,64) end,
        step=function(p,k,c) local x,y=c.ring(p.th,p.pad,p.pad); put(p.f,x,y+p.fall*k); p.f.TextColor3=c.col:Lerp(Color3.new(1,1,1),.35); p.f.TextTransparency=1-math.min(1,c.amp*1.1*math.min(1,(1-k)*3)) end,
    },function(p) return new("TextLabel",{AnchorPoint=Vector2.new(.5,.5),Size=UDim2.fromOffset(24,26),BackgroundTransparency=1,Font=Enum.Font.Code,TextSize=20,Text="0",ZIndex=1,Visible=false},p) end)
    return {em=em}
end,emitUpdate)
defStyle("Fireflies",function(b)
    local st={}
    for i=1,7 do st[i]={f=frameAt(b,UDim2.fromOffset(5,5),Color3.new(1,1,1),1,999),sx=rnd(.3,.7),sy=rnd(.4,.9),px=rnd(0,6.28),py=rnd(0,6.28)}; st[i].f.Visible=true end
    return st
end,function(st,c) for _,s in ipairs(st) do put(s.f,c.ring(c.t*s.sx+s.px,12,8)); s.f.BackgroundColor3=c.col; s.f.BackgroundTransparency=1-c.amp*(.35+.65*(.5+.5*math.sin(c.t*1.6+s.px))) end end)
defStyle("Frost",function(b)
    local fr=frameAt(b,UDim2.fromOffset(0,0),Color3.fromRGB(191,239,255),1,30); fr.Visible=true
    local s=new("UIStroke",{Thickness=10,Color=Color3.fromRGB(191,239,255),Transparency=.7,ApplyStrokeMode=Enum.ApplyStrokeMode.Border},fr)
    local em=makeEmitter(b,14,{
        rate=5,life=function() return rnd(2.2,3.4) end,
        spawn=function(p,c) p.x=rnd(-c.w/2,c.w/2); p.y=-c.h/2-6; p.sw=rnd(-16,16) end,
        step=function(p,k,c) put(p.f,p.x+p.sw*math.sin(k*6),p.y+(c.h+16)*k); p.f.BackgroundTransparency=1-c.amp*(.9-.4*k) end,
    },circleMaker(UDim2.fromOffset(3,3),Color3.fromRGB(232,248,255)))
    return {fr=fr,s=s,em=em}
end,function(st,c) st.fr.Size=UDim2.fromOffset(c.w+14,c.h+14); st.s.Transparency=1-c.amp*.6; runEmitter(st.em,c) end)
defStyle("Sunburst",function(b)
    local rays={}; for i=1,8 do rays[i]=frameAt(b,UDim2.fromOffset(2,10),Color3.new(1,1,1),1); rays[i].Visible=true end
    return rays
end,function(rays,c)
    local len=(c.w+c.h)*.9
    for i,r in ipairs(rays) do put(r,0,0); r.Size=UDim2.fromOffset(2,len); r.Rotation=c.t*14+(i-1)*45; r.BackgroundColor3=c.col; r.BackgroundTransparency=1-c.amp*.22 end
end)
defStyle("Embers",emitBuild(16,{
    rate=9,life=function() return rnd(1.1,1.8) end,
    spawn=function(p,c) p.x=rnd(-c.w/2,c.w/2); p.y=(math.random()<.5) and (-c.h/2) or (c.h/2); p.dir=(p.y<0) and -1 or 1; p.drift=rnd(-18,18) end,
    step=function(p,k,c) put(p.f,p.x+p.drift*k,p.y+p.dir*30*k); p.f.BackgroundColor3=c.col:Lerp(Color3.fromRGB(180,20,10),k); p.f.BackgroundTransparency=1-c.amp*(1-k) end,
},circleMaker(UDim2.fromOffset(3,3),Color3.new(1,1,1))),emitUpdate)
defStyle("Shadow",emitBuild(10,{
    rate=4,life=function() return rnd(1.5,2.2) end,
    spawn=function(p,c) p.x=rnd(-c.w/3,c.w/3); p.y=rnd(-c.h/3,c.h/3); p.up=(math.random()<.5) and -1 or 1; p.dx=rnd(-12,12); p.s0=rnd(14,24) end,
    step=function(p,k,c) local s=p.s0*(.5+1.1*k); put(p.f,p.x+p.dx*k,p.y+p.up*36*k); p.f.Size=UDim2.fromOffset(s,s); p.f.BackgroundTransparency=1-c.amp*.85*(1-k); local st=p.f:FindFirstChildOfClass("UIStroke"); if st then st.Transparency=1-c.amp*.6*(1-k) end end,
},function(p) local f=frameAt(p,UDim2.fromOffset(14,14),Color3.fromRGB(4,4,6),1,999); new("UIStroke",{Thickness=2,Color=Color3.fromRGB(122,76,255)},f); return f end),emitUpdate)
defStyle("Comet Trail",function(b,f)
    local heads={frameAt(f,UDim2.fromOffset(7,7),Color3.new(1,1,1),0,999),frameAt(f,UDim2.fromOffset(7,7),Color3.new(1,1,1),0,999)}
    for _,h in ipairs(heads) do h.Visible=true end
    local em=makeEmitter(b,40,{
        rate=40,life=function() return rnd(.35,.6) end,
        spawn=function(p,c) local hp=c.heads[math.random(#c.heads)]; p.x,p.y=hp.X,hp.Y end,
        step=function(p,k,c) local s=4*(1-k); put(p.f,p.x,p.y); p.f.Size=UDim2.fromOffset(s,s); p.f.BackgroundColor3=c.col; p.f.BackgroundTransparency=k end,
    },circleMaker(UDim2.fromOffset(4,4),Color3.new(1,1,1)))
    return {heads=heads,em=em}
end,function(st,c)
    c.heads={}
    for i,h in ipairs(st.heads) do local th=c.t*1.6+(i-1)*math.pi; local x,y=c.ring(th,12,10); c.heads[i]=Vector2.new(x,y); put(h,x,y); h.BackgroundColor3=c.col; h.BackgroundTransparency=1-c.amp end
    runEmitter(st.em,c)
end)
defStyle("Gravity Pull",function(b)
    local core=frameAt(b,UDim2.fromOffset(0,0),Color3.fromRGB(40,200,255),1,999); core.Visible=true
    local em=makeEmitter(b,14,{
        rate=12,life=function() return rnd(.9,1.3) end,
        spawn=function(p,c) local th=rnd(0,math.pi*2); p.sx,p.sy=c.ring(th,rnd(28,40),rnd(20,30)) end,
        step=function(p,k,c) put(p.f,p.sx*(1-k),p.sy*(1-k)); p.f.BackgroundColor3=c.col; p.f.BackgroundTransparency=1-c.amp*math.sin(k*math.pi) end,
    },circleMaker(UDim2.fromOffset(4,4),Color3.new(1,1,1)))
    return {core=core,em=em}
end,function(st,c)
    local pulse=.5+.5*math.sin(c.t*3); st.core.Size=UDim2.fromOffset(c.w*1.2,c.h*1.6); st.core.BackgroundColor3=c.col; st.core.BackgroundTransparency=1-c.amp*(.12+.12*pulse); runEmitter(st.em,c)
end)

local function buildAura(gui,target,cfg,visibleFn)
    local styles={}
    for _,name in ipairs(AURA_STYLE_NAMES) do
        local b=new("Frame",{Name="Aura_"..name,AnchorPoint=Vector2.new(.5,.5),Size=UDim2.fromOffset(0,0),BackgroundTransparency=1,BorderSizePixel=0,ZIndex=0,Visible=false},gui)
        local f=new("Frame",{Name="AuraFront_"..name,AnchorPoint=Vector2.new(.5,.5),Size=UDim2.fromOffset(0,0),BackgroundTransparency=1,BorderSizePixel=0,ZIndex=2,Visible=false},gui)
        styles[name]={back=b,front=f,st=STYLE_DEFS[name].build(b,f)}
    end
    local t0=os.clock(); local conn
    conn=RunService.Heartbeat:Connect(function(dt)
        if not gui.Parent then conn:Disconnect() return end
        local on=cfg.Enabled and visibleFn()
        local w,h=target.AbsoluteSize.X,target.AbsoluteSize.Y; local t=os.clock()-t0
        local shape=cfg.Shape or "ellipse"
        local c={t=t,dt=dt,w=w,h=h,col=cfg.Color,amp=cfg.Intensity,pulse=.5+.5*math.sin(t*2.2)}
        c.ring=function(th,dx,dy) if shape=="rect" then return rectPt(th,w/2+dx,h/2+dy) end return math.cos(th)*(w/2+dx),math.sin(th)*(h/2+dy) end
        local ap=target.AnchorPoint; local center=target.Position+UDim2.fromOffset((.5-ap.X)*w,(.5-ap.Y)*h)
        for name,s in pairs(styles) do
            local active=on and cfg.Style==name
            s.back.Visible=active; s.front.Visible=active
            if active then s.back.Position=center; s.front.Position=center; STYLE_DEFS[name].update(s.st,c) end
        end
    end)
    gui.Destroying:Connect(function() if conn then conn:Disconnect() end end)
end

function WindStyle:CreateWindow(opts)
    opts=opts or {}
    local title=opts.Title or "My Hub"; local subtitle=opts.Subtitle or "v1.0"
    local size=opts.Size or UDim2.fromOffset(540,330)
    local bgImage=opts.Background or "rbxassetid://79268589053692"; local iconImg=opts.Icon or "rbxassetid://79268589053692"
    local gui=new("ScreenGui",{Name="WindStyleUI",ResetOnSpawn=false,IgnoreGuiInset=false,DisplayOrder=999,ZIndexBehavior=Enum.ZIndexBehavior.Sibling})
    if not pcall(function() gui.Parent=game:GetService("CoreGui") end) or not gui.Parent then gui.Parent=Players.LocalPlayer:WaitForChild("PlayerGui") end
    local pill=new("TextButton",{Name="OpenButton",AnchorPoint=Vector2.new(.5,0),Position=UDim2.new(.5,0,0,14),Size=UDim2.fromOffset(152,40),BackgroundColor3=T.Bg,AutoButtonColor=false,Text=""},gui)
    local pillLabel=opts.PillText or ("⚡ "..title); local textW=100
    pcall(function() textW=game:GetService("TextService"):GetTextSize(pillLabel,12,Enum.Font.GothamBold,Vector2.new(1000,20)).X end)
    pill.Size=UDim2.fromOffset(math.clamp(math.ceil(textW)+62,120,280),40); round(pill,20); stroke(pill,Color3.fromRGB(58,58,64))
    local pillIcon=new("ImageLabel",{Size=UDim2.fromOffset(28,28),Position=UDim2.new(0,6,.5,-14),BackgroundColor3=Color3.fromRGB(30,30,32),Image=iconImg,ScaleType=Enum.ScaleType.Crop},pill)
    round(pillIcon,14); stroke(pillIcon,T.Accent)
    local pillText=label(pill,pillLabel,12,T.Text,Enum.Font.GothamBold); pillText.Position=UDim2.fromOffset(42,0); pillText.Size=UDim2.new(1,-54,1,0); pillText.TextTruncate=Enum.TextTruncate.AtEnd
    local pillScale=new("UIScale",{Scale=1},pill)
    local win=new("CanvasGroup",{Name="Window",AnchorPoint=Vector2.new(.5,.5),Position=UDim2.fromScale(.5,.5),Size=size,BackgroundColor3=T.Bg,GroupTransparency=1,Visible=false},gui)
    round(win,14); stroke(win,Color3.fromRGB(52,52,58)); local winScale=new("UIScale",{Scale=.85},win)
    new("ImageLabel",{Name="BackgroundImage",Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Image=bgImage,ScaleType=Enum.ScaleType.Crop,ImageTransparency=0},win)
    new("Frame",{Name="BackgroundDim",Size=UDim2.fromScale(1,1),BackgroundColor3=T.Bg,BackgroundTransparency=.45,BorderSizePixel=0},win)
    local top=new("Frame",{Size=UDim2.new(1,0,0,42),BackgroundColor3=T.Top,BackgroundTransparency=.2,BorderSizePixel=0},win)
    new("Frame",{Size=UDim2.new(1,0,0,1),Position=UDim2.new(0,0,1,-1),BackgroundColor3=T.Stroke,BorderSizePixel=0},top)
    local logo=new("ImageLabel",{Size=UDim2.fromOffset(24,24),Position=UDim2.fromOffset(12,9),BackgroundColor3=Color3.fromRGB(30,30,32),Image=iconImg,ScaleType=Enum.ScaleType.Crop},top); round(logo,7)
    local titleRow=new("Frame",{Position=UDim2.fromOffset(44,0),Size=UDim2.new(1,-96,1,0),BackgroundTransparency=1,ClipsDescendants=true},top)
    new("UIListLayout",{FillDirection=Enum.FillDirection.Horizontal,Padding=UDim.new(0,8),VerticalAlignment=Enum.VerticalAlignment.Center,SortOrder=Enum.SortOrder.LayoutOrder},titleRow)
    local titleL=label(titleRow,title,13,T.Text,Enum.Font.GothamBold); titleL.Size=UDim2.fromOffset(0,20); titleL.AutomaticSize=Enum.AutomaticSize.X; titleL.LayoutOrder=1
    local chip=new("TextLabel",{BackgroundColor3=Color3.fromRGB(32,32,34),Text=subtitle,TextColor3=T.Sub,TextSize=11,Font=Enum.Font.GothamMedium,Size=UDim2.fromOffset(38,18),LayoutOrder=2},titleRow); round(chip,6)
    local function winButton(glyph,xOff)
        local b=new("TextButton",{AnchorPoint=Vector2.new(1,.5),Position=UDim2.new(1,xOff,.5,0),Size=UDim2.fromOffset(24,24),BackgroundColor3=Color3.fromRGB(38,38,42),AutoButtonColor=false,Text=glyph,TextColor3=T.Text,TextSize=15,Font=Enum.Font.GothamBold},top)
        round(b,12)
        b.MouseEnter:Connect(function() tween(b,FAST,{BackgroundColor3=Color3.fromRGB(58,58,64)}) end)
        b.MouseLeave:Connect(function() tween(b,FAST,{BackgroundColor3=Color3.fromRGB(38,38,42)}) end)
        return b
    end
    local closeBtn=winButton("×",-10); local minBtn=winButton("–",-40)
    local side=new("Frame",{Position=UDim2.fromOffset(0,42),Size=UDim2.new(0,140,1,-42),BackgroundColor3=T.Side,BackgroundTransparency=.25,BorderSizePixel=0},win)
    new("Frame",{Size=UDim2.new(0,1,1,0),Position=UDim2.new(1,-1,0,0),BackgroundColor3=T.Stroke,BorderSizePixel=0},side)
    local menuL=label(side,"Menu",11,Color3.fromRGB(108,108,116)); menuL.Position=UDim2.fromOffset(14,10); menuL.Size=UDim2.fromOffset(100,14)
    local tabList=new("Frame",{Position=UDim2.fromOffset(8,30),Size=UDim2.new(1,-16,1,-38),BackgroundTransparency=1},side)
    new("UIListLayout",{Padding=UDim.new(0,3),SortOrder=Enum.SortOrder.LayoutOrder},tabList)
    local content=new("Frame",{Position=UDim2.fromOffset(140,42),Size=UDim2.new(1,-140,1,-42),BackgroundTransparency=1},win)
    local function applyLayout()
        local avail=gui.AbsoluteSize
        if avail.X<1 or avail.Y<1 then local cam=workspace.CurrentCamera; avail=cam and cam.ViewportSize or Vector2.new(800,400) end
        local w=math.min(size.X.Offset,math.max(avail.X-24,280)); local h=math.min(size.Y.Offset,math.max(avail.Y-24,200))
        win.Size=UDim2.fromOffset(w,h); local sw=(w<480) and 112 or 140
        side.Size=UDim2.new(0,sw,1,-42); content.Position=UDim2.fromOffset(sw,42); content.Size=UDim2.new(1,-sw,1,-42)
    end
    applyLayout(); bind(gui:GetPropertyChangedSignal("AbsoluteSize"),applyLayout)
    local notifContainer=new("Frame",{Name="Notifications",AnchorPoint=Vector2.new(1,0),Position=UDim2.new(1,-16,0,16),Size=UDim2.new(0,240,1,-32),BackgroundTransparency=1},gui)
    new("UIListLayout",{Padding=UDim.new(0,8),HorizontalAlignment=Enum.HorizontalAlignment.Right,SortOrder=Enum.SortOrder.LayoutOrder},notifContainer)
    local isOpen,busy=false,false
    local Window={Gui=gui,Window=win}
    function Window:Notify(cfg)
        cfg=cfg or {}
        local f=new("Frame",{Size=UDim2.fromOffset(240,62),BackgroundColor3=T.Card,BackgroundTransparency=1},notifContainer)
        round(f,10); stroke(f)
        local t=label(f,cfg.Title or "Notification",13,T.Text,Enum.Font.GothamBold); t.Size=UDim2.new(1,-28,0,18); t.Position=UDim2.fromOffset(14,10)
        local c=label(f,cfg.Content or "",11,T.Sub,Enum.Font.Gotham); c.Size=UDim2.new(1,-28,0,30); c.Position=UDim2.fromOffset(14,28); c.TextWrapped=true; c.TextYAlignment=Enum.TextYAlignment.Top
        tween(f,FAST,{BackgroundTransparency=0})
        task.delay(cfg.Duration or 3,function() if f.Parent then tween(f,CLOSE_INFO,{BackgroundTransparency=1}); task.wait(.2); if f.Parent then f:Destroy() end end end)
    end
    function Window:Open(dur)
        if isOpen or busy then return end
        busy=true
        local info=dur and TweenInfo.new(dur,Enum.EasingStyle.Quad,Enum.EasingDirection.Out) or OPEN_INFO
        tween(pillScale,CLOSE_INFO,{Scale=0}).Completed:Wait()
        pill.Visible=false; win.Visible=true; winScale.Scale,win.GroupTransparency=.85,1
        tween(winScale,info,{Scale=1}); tween(win,info,{GroupTransparency=0}).Completed:Wait()
        isOpen,busy=true,false
    end
    function Window:Close()
        if not isOpen or busy then return end
        busy=true
        tween(winScale,CLOSE_INFO,{Scale=.85}); tween(win,CLOSE_INFO,{GroupTransparency=1}).Completed:Wait()
        win.Visible=false; pill.Visible=true; pillScale.Scale=0
        tween(pillScale,OPEN_INFO,{Scale=1}).Completed:Wait()
        isOpen,busy=false,false
    end
    local dim=new("TextButton",{Name="ConfirmOverlay",Size=UDim2.fromScale(1,1),BackgroundColor3=Color3.new(0,0,0),BackgroundTransparency=1,Text="",AutoButtonColor=false,Visible=false,ZIndex=50},win)
    local box=new("Frame",{AnchorPoint=Vector2.new(.5,.5),Position=UDim2.fromScale(.5,.5),Size=UDim2.fromOffset(270,128),BackgroundColor3=T.Card,Active=true,ZIndex=51},dim)
    round(box,12); stroke(box,Color3.fromRGB(58,58,64)); local boxScale=new("UIScale",{Scale=.85},box)
    local dTitle=label(box,"Close GUI?",14,T.Text,Enum.Font.GothamBold); dTitle.Position=UDim2.fromOffset(16,14); dTitle.Size=UDim2.new(1,-32,0,20); dTitle.ZIndex=52
    local dDesc=label(box,"Are you sure you want to close this GUI? It will be removed completely.",12,T.Sub,Enum.Font.Gotham)
    dDesc.Position=UDim2.fromOffset(16,38); dDesc.Size=UDim2.new(1,-32,0,32); dDesc.TextWrapped=true; dDesc.TextYAlignment=Enum.TextYAlignment.Top; dDesc.ZIndex=52
    local function dialogButton(text,bg,fg,right)
        local b=new("TextButton",{AnchorPoint=Vector2.new(right and 1 or 0,0),Position=UDim2.new(right and 1 or 0,right and -16 or 16,1,-46),Size=UDim2.new(.5,-22,0,32),BackgroundColor3=bg,AutoButtonColor=false,Text=text,TextColor3=fg,TextSize=13,Font=Enum.Font.GothamBold,ZIndex=52},box)
        round(b,8)
        local hover=Color3.new(math.min(bg.R+.08,1),math.min(bg.G+.08,1),math.min(bg.B+.08,1))
        b.MouseEnter:Connect(function() tween(b,FAST,{BackgroundColor3=hover}) end)
        b.MouseLeave:Connect(function() tween(b,FAST,{BackgroundColor3=bg}) end)
        return b
    end
    local noBtn=dialogButton("No",Color3.fromRGB(44,44,48),T.Text,false)
    local yesBtn=dialogButton("Yes",Color3.fromRGB(255,85,85),Color3.fromRGB(255,255,255),true)
    local confirming=false
    local function hideConfirm() if not confirming then return end tween(boxScale,CLOSE_INFO,{Scale=.85}); tween(dim,FAST,{BackgroundTransparency=1}).Completed:Wait(); dim.Visible=false; confirming=false end
    function Window:Confirm() if confirming or not isOpen or busy then return end confirming=true; dim.Visible=true; boxScale.Scale=.85; tween(dim,FAST,{BackgroundTransparency=.45}); tween(boxScale,OPEN_INFO,{Scale=1}) end
    function Window:Destroy() for _,c in ipairs(Connections) do c:Disconnect() end table.clear(Connections); tween(winScale,CLOSE_INFO,{Scale=.85}); tween(win,CLOSE_INFO,{GroupTransparency=1}).Completed:Wait(); gui:Destroy() end
    yesBtn.MouseButton1Click:Connect(function() Window:Destroy() end)
    noBtn.MouseButton1Click:Connect(hideConfirm); dim.MouseButton1Click:Connect(hideConfirm)
    local pillMoved=makeDraggable(pill,pill)
    pill.MouseButton1Click:Connect(function() if not pillMoved() then Window:Open() end end)
    pill.Visible=false
    buildAura(gui,pill,AURA,function() return pill.Visible end)
    buildAura(gui,win,WIN_AURA,function() return win.Visible end)
    makeDraggable(top,win)
    closeBtn.MouseButton1Click:Connect(function() Window:Confirm() end)
    minBtn.MouseButton1Click:Connect(function() Window:Close() end)
    -- keys that open/close the window; ignored while a text box has focus (chat, search boxes) or the confirm dialog is up
    local toggleKeys={}
    if opts.ToggleKey then toggleKeys[opts.ToggleKey]=true end
    for _,k in ipairs(opts.ToggleKeys or {}) do toggleKeys[k]=true end
    if next(toggleKeys) then
        bind(UserInputService.InputBegan,function(input,processed)
            if processed or confirming or not toggleKeys[input.KeyCode] then return end
            if UserInputService:GetFocusedTextBox() then return end
            if isOpen then Window:Close() else Window:Open() end
        end)
    end
    local tabs={}
    function Window:Tab(name,icon,hidden)
        local order=0; local tab={}
        local btn=new("TextButton",{Size=UDim2.new(1,0,0,34),BackgroundColor3=T.CardSel,BackgroundTransparency=1,AutoButtonColor=false,Text="",LayoutOrder=#tabs+1},tabList)
        round(btn,8); btn.Visible=not hidden
        local bar=new("Frame",{Size=UDim2.new(0,3,.5,0),Position=UDim2.new(0,0,.25,0),BackgroundColor3=T.Accent,BorderSizePixel=0,Visible=false},btn); round(bar,2)
        local ic
        if icon and tostring(icon):find("rbxassetid") then
            ic=new("ImageLabel",{BackgroundTransparency=1,Image=icon,ImageColor3=T.Sub,Size=UDim2.fromOffset(16,16),Position=UDim2.new(0,12,.5,-8)},btn)
        else
            ic=new("TextLabel",{BackgroundTransparency=1,Text=icon or "•",TextColor3=T.Sub,TextSize=14,Font=Enum.Font.GothamBold,Size=UDim2.fromOffset(16,16),Position=UDim2.new(0,12,.5,-8)},btn)
        end
        local nameL=label(btn,name,13,T.Sub); nameL.Position=UDim2.fromOffset(36,0); nameL.Size=UDim2.new(1,-40,1,0)
        local page=new("ScrollingFrame",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=3,ScrollBarImageColor3=T.Stroke,AutomaticCanvasSize=Enum.AutomaticSize.Y,CanvasSize=UDim2.new(),Visible=false},content)
        new("UIListLayout",{Padding=UDim.new(0,7),SortOrder=Enum.SortOrder.LayoutOrder},page)
        new("UIPadding",{PaddingTop=UDim.new(0,12),PaddingBottom=UDim.new(0,12),PaddingLeft=UDim.new(0,14),PaddingRight=UDim.new(0,14)},page)
        local pageTitle=label(page,name,15,T.Text,Enum.Font.GothamBold); pageTitle.Size=UDim2.new(1,0,0,22); pageTitle.LayoutOrder=0
        function tab:SetActive(on)
            page.Visible=on; bar.Visible=on
            tween(btn,FAST,{BackgroundTransparency=on and 0 or 1})
            nameL.TextColor3=on and T.Text or T.Sub
            if ic:IsA("ImageLabel") then ic.ImageColor3=on and T.Accent or T.Sub else ic.TextColor3=on and T.Accent or T.Sub end
        end
        btn.MouseButton1Click:Connect(function() for _,t in ipairs(tabs) do t:SetActive(t==tab) end end)
        table.insert(tabs,tab)
        if not hidden and not Window._autoActive then Window._autoActive=true; tab:SetActive(true) end
        local function card(height,titleText,desc)
            order+=1
            local f=new("Frame",{Size=UDim2.new(1,0,0,height),AutomaticSize=Enum.AutomaticSize.Y,BackgroundColor3=T.Card,BackgroundTransparency=.15,LayoutOrder=order},page)
            round(f,10); stroke(f)
            local t=label(f,titleText,13,T.Text); t.Size=UDim2.new(1,-90,0,18); t.TextTruncate=Enum.TextTruncate.AtEnd; t.Position=UDim2.fromOffset(14,desc and 9 or (height-18)/2)
            if desc then
                local d=label(f,desc,11,T.Sub,Enum.Font.Gotham); d.Size=UDim2.new(1,-90,0,14); d.Position=UDim2.fromOffset(14,28)
                d.TextWrapped=true; d.TextYAlignment=Enum.TextYAlignment.Top; d.AutomaticSize=Enum.AutomaticSize.Y
                new("UIPadding",{PaddingBottom=UDim.new(0,10)},d)
            end
            return f
        end
        local function hitbox(parent) return new("TextButton",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text="",ZIndex=5},parent) end
        function tab:Toggle(cfg)
            local state=cfg.Default==true
            local f=card(cfg.Desc and 52 or 44,cfg.Title or "Toggle",cfg.Desc)
            local sw=new("Frame",{AnchorPoint=Vector2.new(1,.5),Position=UDim2.new(1,-14,.5,0),Size=UDim2.fromOffset(38,20),BackgroundColor3=state and T.Accent or T.Off},f); round(sw,10)
            local knob=new("Frame",{Size=UDim2.fromOffset(14,14),Position=state and UDim2.fromOffset(21,3) or UDim2.fromOffset(3,3),BackgroundColor3=state and T.OnAcc or T.Text},sw); round(knob,7)
            local function set(v,silent)
                state=v
                tween(sw,FAST,{BackgroundColor3=v and T.Accent or T.Off})
                tween(knob,FAST,{Position=v and UDim2.fromOffset(21,3) or UDim2.fromOffset(3,3),BackgroundColor3=v and T.OnAcc or T.Text})
                if not silent and cfg.Callback then task.spawn(cfg.Callback,v) end
            end
            hitbox(f).MouseButton1Click:Connect(function() set(not state) end)
            return {Set=function(_,v) set(v) end, Get=function() return state end}
        end
        function tab:Slider(cfg)
            local min,max,step=cfg.Min or 0,cfg.Max or 100,cfg.Step or 1; local value=cfg.Default or min
            local f=card(62,cfg.Title or "Slider",cfg.Desc)
            if cfg.Desc then
                f:FindFirstChildOfClass("TextLabel").Position=UDim2.fromOffset(14,6)
                local dd=nil
                for _,ch in ipairs(f:GetChildren()) do if ch:IsA("TextLabel") and ch.Text==cfg.Desc then dd=ch break end end
                if dd then dd.Position=UDim2.fromOffset(14,24) end
            else
                f:FindFirstChildOfClass("TextLabel").Position=UDim2.fromOffset(14,8)
            end
            local valL=label(f,tostring(value),12,T.Accent,Enum.Font.GothamBold)
            valL.TextXAlignment=Enum.TextXAlignment.Right; valL.AnchorPoint=Vector2.new(1,0); valL.Position=UDim2.new(1,-14,0,9); valL.Size=UDim2.fromOffset(60,18)
            local track=new("Frame",{Position=UDim2.new(0,14,0,40),Size=UDim2.new(1,-28,0,6),BackgroundColor3=T.Off},f); round(track,3)
            local fill=new("Frame",{Size=UDim2.fromScale(0,1),BackgroundColor3=T.Accent},track); round(fill,3)
            local knob=new("Frame",{AnchorPoint=Vector2.new(.5,.5),Size=UDim2.fromOffset(14,14),Position=UDim2.fromScale(0,.5),BackgroundColor3=T.Text},track); round(knob,7)
            local function set(v,silent)
                v=math.clamp(math.floor((v-min)/step+.5)*step+min,min,max); value=v
                local a=(v-min)/math.max(max-min,1); fill.Size=UDim2.fromScale(a,1); knob.Position=UDim2.fromScale(a,.5); valL.Text=tostring(v)
                if not silent and cfg.Callback then task.spawn(cfg.Callback,v) end
            end
            set(value,true)
            local dragging=false
            local hit=new("TextButton",{Position=UDim2.new(0,8,0,30),Size=UDim2.new(1,-16,0,26),BackgroundTransparency=1,Text="",ZIndex=5},f)
            local function fromInput(input) local a=math.clamp((input.Position.X-track.AbsolutePosition.X)/track.AbsoluteSize.X,0,1); set(min+a*(max-min)) end
            hit.InputBegan:Connect(function(input) if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then dragging=true; page.ScrollingEnabled=false; fromInput(input) end end)
            bind(UserInputService.InputChanged,function(input) if dragging and (input.UserInputType==Enum.UserInputType.MouseMovement or input.UserInputType==Enum.UserInputType.Touch) then fromInput(input) end end)
            bind(UserInputService.InputEnded,function(input) if input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.Touch then dragging=false; page.ScrollingEnabled=true end end)
            return {Set=function(_,v) set(v) end, Get=function() return value end}
        end
        function tab:Button(cfg)
            local f=card(cfg.Desc and 52 or 44,cfg.Title or "Button",cfg.Desc)
            local arrow=label(f,"›",20,T.Sub,Enum.Font.GothamBold); arrow.TextXAlignment=Enum.TextXAlignment.Right; arrow.AnchorPoint=Vector2.new(1,.5); arrow.Position=UDim2.new(1,-14,.5,-1); arrow.Size=UDim2.fromOffset(20,24)
            local h=hitbox(f)
            h.MouseEnter:Connect(function() tween(f,FAST,{BackgroundColor3=Color3.fromRGB(36,36,38)}) end)
            h.MouseLeave:Connect(function() tween(f,FAST,{BackgroundColor3=T.Card}) end)
            h.MouseButton1Click:Connect(function() f.BackgroundColor3=Color3.fromRGB(52,52,56); tween(f,FAST,{BackgroundColor3=T.Card}); if cfg.Callback then task.spawn(cfg.Callback) end end)
        end
        function tab:Dropdown(cfg)
            local values=cfg.Values or {}; local idx=table.find(values,cfg.Default) or 1
            local f=card(44,cfg.Title or "Dropdown")
            local cur=label(f,(values[idx] or "").."  ▾",12,T.Sub); cur.TextXAlignment=Enum.TextXAlignment.Right; cur.AnchorPoint=Vector2.new(1,.5); cur.Position=UDim2.new(1,-14,.5,0); cur.Size=UDim2.fromOffset(100,18)
            hitbox(f).MouseButton1Click:Connect(function() idx=idx%#values+1; cur.Text=values[idx].."  ▾"; if cfg.Callback then task.spawn(cfg.Callback,values[idx]) end end)
        end
        function tab:Paragraph(cfg)
            order+=1
            local f=new("Frame",{Size=UDim2.new(1,0,0,58),AutomaticSize=Enum.AutomaticSize.Y,BackgroundColor3=T.Card,BackgroundTransparency=.15,LayoutOrder=order},page)
            round(f,10); stroke(f)
            local t=label(f,cfg.Title or "",13,T.Text,Enum.Font.GothamMedium); t.Size=UDim2.new(1,-28,0,18); t.Position=UDim2.fromOffset(14,9)
            local d=label(f,cfg.Desc or "",11,cfg.Color or T.Sub,Enum.Font.Gotham); d.Size=UDim2.new(1,-28,0,30); d.Position=UDim2.fromOffset(14,28); d.TextWrapped=true; d.TextYAlignment=Enum.TextYAlignment.Top; d.AutomaticSize=Enum.AutomaticSize.Y
            new("UIPadding",{PaddingBottom=UDim.new(0,10)},d)
            local api={}
            function api:SetDesc(text) d.Text=text end
            function api:SetColor(c) d.TextColor3=c end
            function api:SetTitle(t2) t.Text=t2 end
            return api
        end
        function tab:Section(cfg)
            order+=1
            local f=new("Frame",{Size=UDim2.new(1,0,0,26),BackgroundTransparency=1,LayoutOrder=order},page)
            local l=label(f,cfg.Title or "Section",cfg.TextSize or 15,T.Text,Enum.Font.GothamBold); l.Size=UDim2.fromScale(1,1); l.TextXAlignment=Enum.TextXAlignment.Left
            return f
        end
        function tab:Custom(height,auto)
            order+=1
            return new("Frame",{Size=UDim2.new(1,0,0,height or 100),AutomaticSize=auto and Enum.AutomaticSize.Y or Enum.AutomaticSize.None,BackgroundTransparency=1,LayoutOrder=order},page)
        end
        function tab:StylePicker(cfg)
            local values=cfg.Values or {}; local curName=cfg.Default or values[1]; order+=1
            local box=new("Frame",{Size=UDim2.new(1,0,0,44),AutomaticSize=Enum.AutomaticSize.Y,BackgroundColor3=T.Card,BackgroundTransparency=.15,ClipsDescendants=true,LayoutOrder=order},page)
            round(box,10); stroke(box)
            new("UIListLayout",{SortOrder=Enum.SortOrder.LayoutOrder},box)
            local head=new("Frame",{Size=UDim2.new(1,0,0,44),BackgroundTransparency=1,LayoutOrder=1},box)
            local title=label(head,cfg.Title or "Style",13,T.Text); title.Size=UDim2.new(1,-170,1,0); title.Position=UDim2.fromOffset(14,0); title.TextTruncate=Enum.TextTruncate.AtEnd
            local curLbl=label(head,curName.."  ▾",12,T.Sub); curLbl.TextXAlignment=Enum.TextXAlignment.Right; curLbl.AnchorPoint=Vector2.new(1,0); curLbl.Size=UDim2.new(0,150,1,0); curLbl.Position=UDim2.new(1,-14,0,0); curLbl.TextTruncate=Enum.TextTruncate.AtEnd
            local toggle=new("TextButton",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text="",AutoButtonColor=false,ZIndex=5},head)
            local grid=new("Frame",{Size=UDim2.new(1,0,0,0),AutomaticSize=Enum.AutomaticSize.Y,BackgroundTransparency=1,Visible=false,LayoutOrder=2},box)
            new("UIGridLayout",{CellSize=UDim2.new(.5,-5,0,46),CellPadding=UDim2.fromOffset(8,6),SortOrder=Enum.SortOrder.LayoutOrder},grid)
            new("UIPadding",{PaddingLeft=UDim.new(0,10),PaddingRight=UDim.new(0,10),PaddingBottom=UDim.new(0,10)},grid)
            local rows,pulses={},{}
            for i,name in ipairs(values) do
                local b=new("TextButton",{Text="",AutoButtonColor=false,BackgroundColor3=Color3.fromRGB(28,28,32),BorderSizePixel=0,LayoutOrder=i},grid); round(b,9)
                local bs=new("UIStroke",{Color=T.Stroke,Thickness=1},b)
                local th=new("Frame",{Size=UDim2.fromOffset(64,30),Position=UDim2.fromOffset(8,8),BackgroundColor3=Color3.fromRGB(11,13,17),BorderSizePixel=0,ClipsDescendants=true},b); round(th,7)
                if cfg.Thumb then local ok,pulse=pcall(cfg.Thumb,th,name); if ok and pulse then pulses[name]=pulse end end
                local nm=label(b,name,11,T.Text); nm.Position=UDim2.fromOffset(80,0); nm.Size=UDim2.new(1,-86,1,0); nm.TextTruncate=Enum.TextTruncate.AtEnd
                rows[name]={b=b,bs=bs}
            end
            local function markSel()
                for name,r in pairs(rows) do r.bs.Color=(name==curName) and T.Accent or T.Stroke; r.bs.Thickness=(name==curName) and 2 or 1 end
                curLbl.Text=curName.."  ▾"
            end
            markSel()
            local conn
            conn=RunService.Heartbeat:Connect(function() if not box.Parent then conn:Disconnect() return end if grid.Visible and pulses[curName] then pulses[curName](os.clock()) end end)
            for name,r in pairs(rows) do r.b.MouseButton1Click:Connect(function() curName=name; markSel(); grid.Visible=false; if cfg.Callback then task.spawn(cfg.Callback,name) end end) end
            toggle.MouseButton1Click:Connect(function() grid.Visible=not grid.Visible end)
        end
        function tab:SubPage(cfg)
            cfg=cfg or {}
            local mainPage=page; local sub={}; local subOpen=false
            local subPage=new("ScrollingFrame",{Name="SubPage",Size=UDim2.fromScale(1,1),BackgroundColor3=T.Bg,BackgroundTransparency=0,BorderSizePixel=0,ScrollBarThickness=3,ScrollBarImageColor3=T.Stroke,AutomaticCanvasSize=Enum.AutomaticSize.Y,CanvasSize=UDim2.new(),Visible=false},content)
            new("UIListLayout",{Padding=UDim.new(0,7),SortOrder=Enum.SortOrder.LayoutOrder},subPage)
            new("UIPadding",{PaddingTop=UDim.new(0,12),PaddingBottom=UDim.new(0,12),PaddingLeft=UDim.new(0,14),PaddingRight=UDim.new(0,14)},subPage)
            local subTitle=label(subPage,cfg.Title or "Page",15,T.Text,Enum.Font.GothamBold); subTitle.Size=UDim2.new(1,0,0,22); subTitle.LayoutOrder=0
            local function sync() subPage.Visible=subOpen and mainPage.Visible end
            mainPage:GetPropertyChangedSignal("Visible"):Connect(sync)
            local function show(toSub) subOpen=toSub; if toSub then subPage.CanvasPosition=Vector2.zero end sync() end
            page=subPage
            tab:Button({Title="‹  Back",Callback=function() show(false) end})
            page=mainPage
            tab:Button({Title=cfg.Title or "Page",Desc=cfg.Desc,Callback=function() show(true) end})
            for _,name in ipairs({"Toggle","Slider","Dropdown","Section","Paragraph","Button","Custom","StylePicker"}) do
                sub[name]=function(_,...) local before=page; page=subPage; local res=table.pack(tab[name](tab,...)); page=before; return table.unpack(res,1,res.n) end
            end
            return sub
        end
        return tab
    end
    return Window
end

--// ============================================================
--// INTRO
--// ============================================================
local INTRO_RAIN_TIME=10.0; local INTRO_OPEN_TIME=5.0; local INTRO_LOAD_TIME=8.2; local INTRO_CELLS=32
local INTRO_GLYPHS={"ア","イ","ウ","エ","オ","カ","キ","ク","ケ","コ","サ","シ","ス","セ","ソ","タ","チ","ツ","テ","ト","ナ","ニ","ヌ","ネ","ノ","ハ","ヒ","フ","0","1","2","3","4","5","6","7","8","9","A","B","C","D","E","F"}
local INTRO_STEPS={{0,"> preparing interface"},{.3,"> building tabs"},{.6,"> loading elements"},{.85,"> almost ready"}}
local INTRO_SOUND={Enabled=true,Volume=.5,Open="rbxasset://sounds/swoosh.wav",Tick="rbxassetid://5954781214",Done="rbxasset://sounds/electronicpingshort.wav"}
local GREEN_DIM=Color3.fromRGB(15,90,43); local GREEN_MID=Color3.fromRGB(27,143,69); local GREEN=Color3.fromRGB(31,168,79)
local GREEN_HEAD=Color3.fromRGB(216,255,230); local GREEN_TEXT=Color3.fromRGB(95,156,116)
local function introGlyph() return INTRO_GLYPHS[math.random(#INTRO_GLYPHS)] end
local function makeThresholds(text) local t={} for i=1,#text do t[i]=math.random()*.85 end return t end
local function scramble(target,thr,k)
    local out={}
    for i=1,#target do local ch=target:sub(i,i); if ch==" " or k>=thr[i] then out[i]=ch else out[i]=introGlyph() end end
    return table.concat(out)
end
local function startIntro()
    local intro=new("ScreenGui",{Name="VDIntro",ResetOnSpawn=false,IgnoreGuiInset=true,DisplayOrder=1000,ZIndexBehavior=Enum.ZIndexBehavior.Sibling})
    if not pcall(function() intro.Parent=game:GetService("CoreGui") end) or not intro.Parent then intro.Parent=Players.LocalPlayer:WaitForChild("PlayerGui") end
    local screen=(Workspace.CurrentCamera and Workspace.CurrentCamera.ViewportSize) or Vector2.new(1280,720)
    local lp=Players.LocalPlayer; local SoundService=game:GetService("SoundService")
    local function playSound(id,looped)
        if not INTRO_SOUND.Enabled or id=="" then return nil end
        local s=new("Sound",{SoundId=id,Volume=INTRO_SOUND.Volume,Looped=looped or false},SoundService)
        s:Play(); if not looped then s.Ended:Connect(function() s:Destroy() end) end
        return s
    end
    local tickSnd=(INTRO_SOUND.Tick~="" and INTRO_SOUND.Enabled) and new("Sound",{SoundId=INTRO_SOUND.Tick,Volume=INTRO_SOUND.Volume*.6},SoundService) or nil
    local lastFilled=-1; local who=(lp and (lp.DisplayName~="" and lp.DisplayName or lp.Name)) or "user"
    local bg=new("CanvasGroup",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,BorderSizePixel=0,GroupTransparency=0},intro)
    local SCALE=math.clamp(screen.Y/720,.7,2); local RAIN_TEXT=math.floor(16*SCALE+.5); local CELL=math.floor(RAIN_TEXT*1.3+.5)
    local rainDrops={}
    for c=0,math.floor(screen.X/CELL) do
        local len=math.random(8,14)
        local drop={x=c*CELL,y=-math.random()*screen.Y,len=len,speed=140+math.random()*160,labels={}}
        for i=1,len do drop.labels[i]=new("TextLabel",{BackgroundTransparency=1,Size=UDim2.fromOffset(CELL,CELL),Font=Enum.Font.Code,TextSize=RAIN_TEXT,Text=introGlyph(),TextColor3=GREEN_MID,ZIndex=1},bg) end
        rainDrops[#rainDrops+1]=drop
    end
    local function makeCard(h)
        local card=new("Frame",{AnchorPoint=Vector2.new(.5,.5),Position=UDim2.fromScale(.5,.5),Size=UDim2.fromOffset(340,h),BackgroundColor3=Color3.fromRGB(2,5,3),BackgroundTransparency=.05,BorderSizePixel=0,Visible=false,ZIndex=5},intro)
        round(card,12); stroke(card,GREEN_MID); local scale=new("UIScale",{Scale=.85},card); return card,scale
    end
    local function mono(parent,text,size,color,y,h,x,w,align)
        return new("TextLabel",{AnchorPoint=Vector2.new(.5,0),BackgroundTransparency=1,Text=text,TextSize=size,TextColor3=color,Font=Enum.Font.Code,TextXAlignment=align or Enum.TextXAlignment.Center,Position=UDim2.new(.5,x or 0,0,y),Size=UDim2.new(0,w or 320,0,h or size+6),ZIndex=6},parent)
    end
    local openCard,openScale=makeCard(150)
    mono(openCard,"⚡",34,GREEN,18,40)
    local titleLbl=mono(openCard,"Stean An Egg",20,GREEN_HEAD,64,26)
    local subLbl=mono(openCard,"> loading, please wait_",12,GREEN_TEXT,96,16)
    local loadCard,loadScale=makeCard(150)
    mono(loadCard,"> LOADING_SYSTEM",15,GREEN_HEAD,16,22)
    local status=mono(loadCard,INTRO_STEPS[1][2],12,GREEN_TEXT,44,16)
    local barrow=new("Frame",{AnchorPoint=Vector2.new(.5,0),Position=UDim2.new(.5,0,0,74),Size=UDim2.fromOffset(300,22),BackgroundColor3=Color3.fromRGB(4,16,10),BorderSizePixel=0,ClipsDescendants=true,ZIndex=6},loadCard)
    round(barrow,4); stroke(barrow,Color3.fromRGB(20,80,44))
    local cellLbls={}
    for i=1,INTRO_CELLS do cellLbls[i]=new("TextLabel",{BackgroundTransparency=1,Size=UDim2.fromOffset(9,22),Position=UDim2.fromOffset(4+(i-1)*9,0),Font=Enum.Font.Code,TextSize=12,Text=introGlyph(),TextColor3=GREEN,TextTransparency=.85,ZIndex=7},barrow) end
    local glitch=new("Frame",{Size=UDim2.fromOffset(2,22),BackgroundColor3=GREEN_HEAD,BorderSizePixel=0,Visible=false,ZIndex=8},barrow)
    local hexLbl=mono(loadCard,"0x00",11,GREEN_TEXT,108,14,-150,120,Enum.TextXAlignment.Left)
    local pctLbl=mono(loadCard,"0%",11,GREEN_TEXT,108,14,30,120,Enum.TextXAlignment.Right)
    local t0=os.clock(); local loadShown,openShown=false,false
    local titleText,subText="Stean An Egg","> loading, please wait_"
    local titleThr,subThr=makeThresholds(titleText),makeThresholds(subText)
    local conn
    conn=RunService.Heartbeat:Connect(function(dt)
        if not intro.Parent then conn:Disconnect() return end
        for _,drop in ipairs(rainDrops) do
            drop.y+=drop.speed*dt
            if drop.y>screen.Y+drop.len*CELL then drop.y=-CELL*math.random(1,6); drop.speed=140+math.random()*160 end
            for i,lbl in ipairs(drop.labels) do
                lbl.Position=UDim2.fromOffset(drop.x,drop.y-(i-1)*CELL)
                if i==1 then lbl.TextColor3=Color3.fromRGB(255,255,255); lbl.TextTransparency=0
                elseif i<4 then lbl.TextColor3=Color3.fromRGB(120,255,160); lbl.TextTransparency=0
                else lbl.TextColor3=Color3.fromRGB(70,255,130); lbl.TextTransparency=.1 end
                if math.random()<.03 then lbl.Text=introGlyph() end
            end
        end
        local el=os.clock()-t0
        if not openShown and el>=INTRO_RAIN_TIME then openShown=true; openCard.Visible=true; tween(openScale,OPEN_INFO,{Scale=1}); playSound(INTRO_SOUND.Open) end
        local loadStart=INTRO_RAIN_TIME+INTRO_OPEN_TIME
        if openShown and not loadShown then local k=math.min((el-INTRO_RAIN_TIME)/INTRO_OPEN_TIME,1); titleLbl.Text=scramble(titleText,titleThr,k); subLbl.Text=scramble(subText,subThr,k) end
        if el<loadStart then return end
        if not loadShown then loadShown=true; openCard.Visible=false; loadCard.Visible=true; loadScale.Scale=.85; tween(loadScale,OPEN_INFO,{Scale=1}) end
        local p=math.min((el-loadStart)/INTRO_LOAD_TIME,1); local filled=math.floor(p*INTRO_CELLS)
        if filled~=lastFilled then lastFilled=filled; if tickSnd then tickSnd.TimePosition=0; tickSnd.PlaybackSpeed=1.1+math.random()*.7; tickSnd:Play() end end
        for i,l in ipairs(cellLbls) do
            if i<=filled then l.TextColor3=GREEN; l.TextTransparency=(math.random()<.04) and .4 or .05; if math.random()<.04 then l.Text=introGlyph() end
            elseif i==filled+1 and p<1 then l.TextColor3=GREEN_HEAD; l.TextTransparency=0; l.Text=introGlyph()
            else l.TextColor3=GREEN; l.TextTransparency=.85 end
        end
        glitch.Visible=p>0 and p<1; glitch.Position=UDim2.fromOffset(math.min(filled,INTRO_CELLS-1)*9+4,0)
        pctLbl.Text=math.floor(p*100).."%"; hexLbl.Text="0x"..string.format("%02X",math.floor(p*255))
        local txt=INTRO_STEPS[1][2]; for _,s in ipairs(INTRO_STEPS) do if p>=s[1] then txt=s[2] end end; status.Text=txt
    end)
    local finishStarted=false
    task.delay(INTRO_RAIN_TIME+INTRO_OPEN_TIME+INTRO_LOAD_TIME+6,function() if intro.Parent and not finishStarted then if conn then conn:Disconnect() end if tickSnd then tickSnd:Destroy() end intro:Destroy() end end)
    return function(onDone)
        finishStarted=true
        while os.clock()-t0<INTRO_RAIN_TIME+INTRO_OPEN_TIME+INTRO_LOAD_TIME do task.wait() end
        status.Text="> wake up, "..who..". done."; playSound(INTRO_SOUND.Done); pctLbl.Text="100%"; hexLbl.Text="0xFF"
        task.wait(.4); tween(loadScale,CLOSE_INFO,{Scale=.9}); task.wait(.2); loadCard.Visible=false
        task.spawn(function() local ok,err=pcall(function() if onDone then onDone(1.6) end end); if not ok then warn("[VD] window open failed: "..tostring(err)) end end)
        tween(bg,TweenInfo.new(1.6,Enum.EasingStyle.Quad,Enum.EasingDirection.Out),{GroupTransparency=1})
        task.wait(1.7); if tickSnd then tickSnd:Destroy() end; intro:Destroy()
    end
end

local finishIntro = startIntro()

--// ============================================================
--// WINDOW + TABS
--// ============================================================
local Win = WindStyle:CreateWindow({Title="Stean An Egg",Subtitle="v1.5",Size=UDim2.fromOffset(580,460),Background="rbxassetid://79268589053692",Icon="rbxassetid://79268589053692",ToggleKey=Enum.KeyCode.RightShift,ToggleKeys={Enum.KeyCode.P}})

local PlayerTab  = Win:Tab("Players","rbxassetid://121572094465765")
local EggAreaTab = Win:Tab("Egg Area","map")
local PredictTab = Win:Tab("Egg Predict","eye")
local MiscTab    = Win:Tab("Misc","rbxassetid://121572094465765")
local SettingsTab= Win:Tab("Settings","rbxassetid://121572094465765")

--// ============================================================
--// PLAYERS TAB
--// ============================================================
local activeHighlights,playerConnections={},{}
PlayerTab:Toggle({Title="Esp Players",Desc="Show Players Location",Default=false,Callback=function(state)
    local LP=Players.LocalPlayer
    local function applyHighlight(p)
        if p==LP then return end
        local function add(ch)
            if not ch or ch:FindFirstChild("PlayerESP_Highlight") then return end
            local h=Instance.new("Highlight"); h.Name="PlayerESP_Highlight"; h.FillColor=Color3.fromRGB(255,0,0); h.FillTransparency=.5
            h.OutlineColor=Color3.fromRGB(255,255,255); h.OutlineTransparency=0; h.DepthMode=Enum.HighlightDepthMode.AlwaysOnTop; h.Parent=ch
            activeHighlights[ch]=h
        end
        if p.Character then add(p.Character) end
        table.insert(playerConnections,p.CharacterAdded:Connect(add))
    end
    if state then
        for _,p in ipairs(Players:GetPlayers()) do applyHighlight(p) end
        table.insert(playerConnections,Players.PlayerAdded:Connect(applyHighlight))
    else
        for ch,h in pairs(activeHighlights) do if h and h.Parent then h:Destroy() end end
        table.clear(activeHighlights)
        for _,c in ipairs(playerConnections) do if c then c:Disconnect() end end
        table.clear(playerConnections)
    end
end})
local instantPromptEnabled=false
local promptOrig=setmetatable({},{__mode="k"}) -- prompt -> HoldDuration it had before Instant Prompt changed it
local promptConn=nil
local function setPromptInstant(d)
    if not d:IsA("ProximityPrompt") then return end
    if promptOrig[d]==nil then promptOrig[d]=d.HoldDuration end
    d.HoldDuration=0
end
PlayerTab:Toggle({Title="Instant Prompt",Desc="Make the Prompt Becomes One Tap",Default=false,Callback=function(state)
    instantPromptEnabled=state
    if promptConn then promptConn:Disconnect(); promptConn=nil end
    if state then
        for _,d in ipairs(workspace:GetDescendants()) do setPromptInstant(d) end
        promptConn=workspace.DescendantAdded:Connect(function(d) if instantPromptEnabled then setPromptInstant(d) end end)
    else
        -- put every prompt back the way it was (before, they stayed at 0 after turning this off)
        for d,v in pairs(promptOrig) do pcall(function() d.HoldDuration=v end) end
        promptOrig=setmetatable({},{__mode="k"})
    end
end})
local playerGui=Players.LocalPlayer:WaitForChild("PlayerGui"); local camera=Workspace.CurrentCamera
local SPOT_1_SAFE=CFrame.new(500.6,70.3,-366.7); local SPOT_2=CFrame.new(546.8,70.3,-364.4)
local INSTANT_SPEED,SLIDE_SPEED=9999,600; local currentSavedCFrame=nil; local antiChaseEnabled,isExecuting=false,false
local autoBusy=false -- true while an Auto flight runs; Anti Chase stays out of its way so the two do not fight over the character
local function updateCamera(c) if c and c:FindFirstChild("Humanoid") then camera.CameraSubject=c.Humanoid end end
local function moveTo(target,speed)
    local char=Players.LocalPlayer.Character; local hrp=char and char:FindFirstChild("HumanoidRootPart"); local hum=char and char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum then return end
    updateCamera(char); hum.PlatformStand=true; local start=hrp.CFrame
    local dist=(start.Position-target.Position).Magnitude; local dur=math.clamp(dist/speed,.01,.35); local el=0
    while el<dur do local dt=RunService.Heartbeat:Wait(); el+=dt; local a=math.clamp(el/dur,0,1); if hrp and hrp.Parent then hrp.CFrame=start:Lerp(target,a); hrp.AssemblyLinearVelocity=Vector3.zero; hrp.AssemblyAngularVelocity=Vector3.zero else break end end
    if hrp and hrp.Parent then hrp.CFrame=target; hrp.AssemblyLinearVelocity=Vector3.zero; hrp.AssemblyAngularVelocity=Vector3.zero end
    if hum and hum.Parent then hum.PlatformStand=false end
end
local function isGuiActive(g) if not g then return false end if g:IsA("ScreenGui") or g:IsA("LayerCollector") then return g.Enabled elseif g:IsA("GuiObject") then return g.Visible end return false end
task.spawn(function()
    while true do
        task.wait(.15)
        if antiChaseEnabled and not isExecuting and not autoBusy then
            local g=playerGui:FindFirstChild("DropHeldEgg")
            if isGuiActive(g) then
                isExecuting=true
                local char=Players.LocalPlayer.Character; local hrp=char and char:FindFirstChild("HumanoidRootPart")
                if hrp then currentSavedCFrame=hrp.CFrame; moveTo(SPOT_1_SAFE,INSTANT_SPEED); moveTo(SPOT_2,SLIDE_SPEED); task.wait(.9); moveTo(currentSavedCFrame,INSTANT_SPEED); updateCamera(char) end
                while isGuiActive(g) do task.wait(.4) end
                task.wait(.8); isExecuting=false
            end
        end
    end
end)
local antiChaseToggle=PlayerTab:Toggle({Title="Anti Chase",Desc="Bugged the Egg Guardian (Sometimes Not Work). Key: C",Default=false,Callback=function(state) antiChaseEnabled=state end})
-- C toggles Anti Chase; ignored while typing in a text box (gp)
bind(UserInputService.InputBegan,function(input,gp)
    if gp or input.KeyCode~=Enum.KeyCode.C or UserInputService:GetFocusedTextBox() then return end
    antiChaseEnabled=not antiChaseEnabled
    if antiChaseToggle and antiChaseToggle.Set then pcall(function() antiChaseToggle:Set(antiChaseEnabled) end) end
    pcall(function() Win:Notify({Title="Anti Chase",Content=antiChaseEnabled and "On" or "Off",Duration=1.5}) end)
end)

--// ============================================================
--// EGG PREDICT
--// ============================================================
do
    local RP=game:GetService("ReplicatedStorage"); local LP=Players.LocalPlayer
    local CP=Color3.fromRGB(255,211,77); local CI=Color3.fromRGB(127,216,255)
    local function tryRequire(inst) if not inst then return nil end local ok,r=pcall(require,inst); return ok and r or nil end
    local function findRS(...) local n=RP for i,name in ipairs({...}) do n=(i==1) and n:WaitForChild(name,10) or (n and n:FindFirstChild(name)); if not n then return nil end end return n end
    local Assets=tryRequire(findRS("Data","Assets")); local EggState=tryRequire(findRS("Client","EggState"))
    local Mutations=tryRequire(findRS("Shared","Modules","Mutations")); local Records=tryRequire(findRS("Shared","Util","EggRecords"))
    local networking=RP:FindFirstChild("Packages"); networking=networking and networking:FindFirstChild("Networking") or nil
    local function fmtM(n) n=tonumber(n) or 0 if n>=1e12 then return string.format("%.2fT",n/1e12) elseif n>=1e9 then return string.format("%.2fB",n/1e9) elseif n>=1e6 then return string.format("%.2fM",n/1e6) elseif n>=1000 then return string.format("%.1fK",n/1000) end return tostring(math.floor(n)) end
    local function fmtW(n) n=tonumber(n) or 0 if n>=1e6 then return string.format("%.1fM Kg",n/1e6) elseif n>=1000 then return string.format("%.1fK Kg",n/1000) end return string.format("%d Kg",math.floor(n+.5)) end
    local function sF(s) s=tonumber(s) or 1; if s>5 then return (s/5)^1.2*19.637875755794113 end return s^1.85 end
    local function mM(m) m=type(m)=="table" and m or {}; if Mutations and type(Mutations.EarningsFor)=="function" then local ok,r=pcall(Mutations.EarningsFor,m); if ok and type(r)=="number" then return r end end return 1 end
    local function aI(cat) cat=tostring(cat); local dir=Assets and Assets.Directory; local e=type(dir)=="table" and dir[cat] or nil; if type(e)~="table" then return {Name=cat,EarningRate=0} end return {Name=tostring(e.DisplayName or cat),EarningRate=tonumber(e.EarningRate) or 0} end
    local function getInc(a,s,m) return a.EarningRate*sF(s)*mM(m) end
    local function rarCol(p) if not p or not p.Rarity then return Color3.fromRGB(150,150,150) end if typeof(p.Rarity.Color)=="Color3" then return p.Rarity.Color end return Color3.fromRGB(150,150,150) end
    local function rarName(p) if not p or type(p.Rarity)~="table" then return "COMMON" end return string.upper(p.Rarity.DisplayName or p.Rarity._id or "COMMON") end
    local function getW(name,s) if not Records then return 0 end local ok,r=pcall(Records.WeightKgForScale,name,s); if ok and tonumber(r) then return tonumber(r) end return 0 end
    local function getImg(name) local info=Assets and Assets.Directory and Assets.Directory[name]; if info then return info.Image or info.Icon or info.Thumbnail or info.AssetId or "" end return "" end
    local function readInv()
        if not EggState or type(EggState.ReadOwnerEggs)~="function" then return {} end
        local ok,data=pcall(EggState.ReadOwnerEggs,LP.UserId); if not ok or type(data)~="table" then return {} end
        local list={}
        for uid,rec in pairs(data) do
            if type(rec)=="table" and rec.AssetCategory then
                local a=aI(rec.AssetCategory); local s=tonumber(rec.AssetScale) or 1; local m=type(rec.Mutations)=="table" and rec.Mutations or {}
                local pi=Assets and Assets.Directory and Assets.Directory[rec.AssetCategory] or nil
                table.insert(list,{Uid=tostring(uid),Name=a.Name,Category=rec.AssetCategory,RarityName=rarName(pi),RarityColor=rarCol(pi),Scale=s,Income=getInc(a,s,m),Weight=getW(rec.AssetCategory,s),Placed=rec.Placement~=nil,PlacementObj=(typeof(rec.Placement)=="Instance") and rec.Placement or nil,Mutations=m,Image=getImg(rec.AssetCategory)})
            end
        end
        return list
    end
    local function findModel(uid)
        local ca=workspace:FindFirstChild("ClientRenderedAssets")
        if ca then local exact=ca:FindFirstChild(tostring(LP.UserId).."_"..uid) or ca:FindFirstChild(uid); if exact then return exact end for _,ch in ipairs(ca:GetChildren()) do if string.find(ch.Name,uid,1,true) then return ch end end end
        return workspace:FindFirstChild(uid,true)
    end
    local function tpPlaced(egg)
        local model=egg.PlacementObj or findModel(egg.Uid); local pos
        if model then if model:IsA("Model") then local p=model.PrimaryPart or model:FindFirstChildWhichIsA("BasePart"); if p then pos=p.Position end elseif model:IsA("BasePart") then pos=model.Position end end
        local char=LP.Character; local hrp=char and char:FindFirstChild("HumanoidRootPart")
        if pos and hrp then hrp.CFrame=CFrame.new(pos+Vector3.new(0,5,0)) else Win:Notify({Title="Teleport Failed",Content="Egg model not found",Duration=3}) end
    end
    local function wearEgg(uid)
        if EggState and type(EggState.WearEggTool)=="function" then local ok=pcall(EggState.WearEggTool,uid); if ok then return true end end
        if networking then local rf=networking:FindFirstChild("RF/EggWorld/AskWearTool"); if rf and rf:IsA("RemoteFunction") then local ok=pcall(rf.InvokeServer,rf,uid); if ok then return true end end end
        return false
    end
    local container=PredictTab:Custom(420)
    container.Size=UDim2.new(1,0,1,-10); container.AutomaticSize=Enum.AutomaticSize.None
    local sFrame=new("Frame",{Size=UDim2.new(1,0,0,28),BackgroundColor3=Color3.fromRGB(35,35,45),BorderSizePixel=0},container); round(sFrame,6)
    new("TextLabel",{Size=UDim2.new(0,28,1,0),Position=UDim2.fromOffset(4,0),BackgroundTransparency=1,Text="🔍",TextColor3=Color3.fromRGB(150,150,160),Font=Enum.Font.GothamBold,TextSize=14},sFrame)
    local sBox=new("TextBox",{Size=UDim2.new(1,-36,1,0),Position=UDim2.fromOffset(32,0),BackgroundTransparency=1,Text="",PlaceholderText="Search pet name...",PlaceholderColor3=Color3.fromRGB(120,120,130),TextColor3=Color3.fromRGB(255,255,255),Font=Enum.Font.Gotham,TextSize=13,TextXAlignment=Enum.TextXAlignment.Left,ClearTextOnFocus=false},sFrame)
    local query=""
    local scroll=new("ScrollingFrame",{Size=UDim2.new(1,0,1,-34),Position=UDim2.fromOffset(0,34),BackgroundTransparency=1,BorderSizePixel=0,ScrollBarThickness=4,ScrollBarImageColor3=Color3.fromRGB(77,255,122),AutomaticCanvasSize=Enum.AutomaticSize.Y,CanvasSize=UDim2.new(0,0,0,0),ScrollingDirection=Enum.ScrollingDirection.Y,ClipsDescendants=true},container)
    new("UIPadding",{PaddingTop=UDim.new(0,4),PaddingLeft=UDim.new(0,4),PaddingRight=UDim.new(0,8),PaddingBottom=UDim.new(0,6)},scroll)
    new("UIGridLayout",{CellSize=UDim2.new(0,120,0,170),CellPadding=UDim2.new(0,8,0,8),SortOrder=Enum.SortOrder.LayoutOrder,HorizontalAlignment=Enum.HorizontalAlignment.Center},scroll)
    local lastHash=""
    local function hash(list) local s={} for _,e in ipairs(list) do s[#s+1]=e end table.sort(s,function(a,b) return a.Uid<b.Uid end) local p={} for _,e in ipairs(s) do p[#p+1]=string.format("%s:%s:%s:%s",e.Uid,tostring(e.Scale),tostring(e.Income),tostring(e.Placed)) end return table.concat(p,"|") end
    local function createCard(egg,index)
        local card=new("Frame",{Name=egg.Uid,Size=UDim2.new(0,120,0,170),BackgroundColor3=Color3.fromRGB(25,25,30),BorderSizePixel=0,LayoutOrder=index,ClipsDescendants=true},scroll); round(card,8)
        local st=new("UIStroke",{Color=egg.RarityColor,Thickness=2},card)
        new("ImageLabel",{Size=UDim2.new(1,-10,.52,0),Position=UDim2.fromOffset(5,5),BackgroundTransparency=1,Image=egg.Image~="" and egg.Image or "rbxassetid://0",ScaleType=Enum.ScaleType.Fit},card)
        new("TextLabel",{Size=UDim2.new(1,-10,0,18),Position=UDim2.new(0,5,.56,0),BackgroundTransparency=1,Text=egg.Name,TextColor3=Color3.fromRGB(255,255,255),Font=Enum.Font.GothamBold,TextScaled=true},card)
        new("TextLabel",{Size=UDim2.new(1,-10,0,12),Position=UDim2.new(0,5,.66,0),BackgroundTransparency=1,Text=egg.RarityName,TextColor3=egg.RarityColor,Font=Enum.Font.GothamBold,TextScaled=true},card)
        new("TextLabel",{Size=UDim2.new(1,-10,0,14),Position=UDim2.new(0,5,.76,0),BackgroundTransparency=1,Text=string.format("x%.2f | %s",egg.Scale,fmtW(egg.Weight)),TextColor3=Color3.fromRGB(200,200,200),Font=Enum.Font.Gotham,TextScaled=true},card)
        new("TextLabel",{Size=UDim2.new(1,-10,0,18),Position=UDim2.new(0,5,.86,0),BackgroundTransparency=1,Text="$"..fmtM(egg.Income).."/s",TextColor3=Color3.fromRGB(77,255,122),Font=Enum.Font.GothamBold,TextScaled=true},card)
        local tag=new("Frame",{Size=UDim2.fromOffset(60,18),Position=UDim2.new(1,-65,0,5),BackgroundColor3=egg.Placed and Color3.fromRGB(150,100,0) or Color3.fromRGB(0,100,150),BackgroundTransparency=.2,BorderSizePixel=0},card); round(tag,4)
        new("TextLabel",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text=egg.Placed and "PLACED" or "INVENTORY",TextColor3=egg.Placed and CP or CI,Font=Enum.Font.GothamBold,TextSize=9},tag)
        local btn=new("TextButton",{Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text=""},card)
        if egg.Placed then btn.MouseButton1Click:Connect(function() tpPlaced(egg) end) else btn.MouseButton1Click:Connect(function() wearEgg(egg.Uid) end) end
        btn.MouseEnter:Connect(function() st.Color=Color3.fromRGB(255,255,255); st.Thickness=3 end)
        btn.MouseLeave:Connect(function() st.Color=egg.RarityColor; st.Thickness=2 end)
    end
    function refresh()
        local all=readInv()
        table.sort(all,function(a,b) if a.Placed~=b.Placed then return a.Placed end return a.Income>b.Income end)
        local filtered={}
        for _,e in ipairs(all) do if query=="" or string.find(string.lower(e.Name),query,1,true) then table.insert(filtered,e) end end
        local h=hash(filtered).."|"..tostring(#all); if h==lastHash then return end; lastHash=h
        for _,ch in ipairs(scroll:GetChildren()) do if ch:IsA("Frame") or ch:IsA("TextLabel") then ch:Destroy() end end
        if #filtered==0 then new("TextLabel",{Size=UDim2.new(1,0,0,50),BackgroundTransparency=1,Text=query~="" and "No pets match your search" or "Inventory Empty",TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamBold,TextSize=16},scroll); return end
        for i,egg in ipairs(filtered) do createCard(egg,i) end
    end
    sBox:GetPropertyChangedSignal("Text"):Connect(function() query=string.lower(sBox.Text or ""); refresh() end)
    task.spawn(function() pcall(refresh) while true do task.wait(1); pcall(refresh) end end)
end

--// ============================================================
--// EGG AREA
--// ============================================================
do
    local RP=game:GetService("ReplicatedStorage"); local LP=Players.LocalPlayer
    local okState,eggState=pcall(function() return require(RP.Client.EggState) end)
    local okAssets,assets=pcall(function() return require(RP.Data.Assets) end)
    local okRecords,records=pcall(function() return require(RP.Shared.Util.EggRecords) end)
    local okMuts,mutations=pcall(function() return require(RP.Shared.Modules.Mutations) end)
    local CARD_W,CARD_H=120,170; local MAX_CARDS=120; local REFRESH_INTERVAL=2; local DROP_POS=Vector3.new(527.4,71.7,-357.8); local ROT_SPEED=45
    local app={mode="instant",wrapper=nil,scroll=nil,searchBox=nil,statusLabel=nil,statusUntil=0,query="",signature="",stateLabels={},rotating={},conns={},activeFlight=nil,activeUid=nil,activeState=nil,flightId=0,windowOpen=true,destroyed=false,updating=false,pendingForce=false}
    local function fmtN(n) n=tonumber(n) or 0 if n>=1e12 then return string.format("%.2fT",n/1e12) end if n>=1e9 then return string.format("%.2fB",n/1e9) end if n>=1e6 then return string.format("%.2fM",n/1e6) end if n>=1e3 then return string.format("%.1fK",n/1e3) end return tostring(math.floor(n)) end
    local function fmtW(n) n=tonumber(n) or 0 if n>=1e6 then return string.format("%.1fM KG",n/1e6) end if n>=1000 then return string.format("%.1fK KG",n/1000) end return string.format("%d KG",math.floor(n+.5)) end
    local function getVal(pi,scale,muts) if not pi then return 0 end local sf=scale>5 and (scale/5)^1.2*19.637875755794113 or scale^1.85 local mm=1 if okMuts and mutations and type(mutations.EarningsFor)=="function" then local ok,r=pcall(mutations.EarningsFor,muts or {}); if ok and type(r)=="number" then mm=r end end return (pi.EarningRate or 0)*sf*mm end
    local function rarName(pi) if not pi or type(pi.Rarity)~="table" then return "COMMON" end return string.upper(pi.Rarity.DisplayName or pi.Rarity._id or "COMMON") end
    local function rarColor(pi) if pi and type(pi.Rarity)=="table" and typeof(pi.Rarity.Color)=="Color3" then return pi.Rarity.Color end return Color3.fromRGB(255,255,255) end
    local function pImg(pi) if not pi then return "" end return pi.Image or pi.Icon or pi.Thumbnail or pi.AssetId or "" end
    local function iPos(i) if not i then return nil end if i:IsA("BasePart") then return i.Position end if i:IsA("Model") then local ok,p=pcall(function() return i:GetPivot().Position end); if ok and p then return p end end return nil end
    local function rUid(k,r) if type(r)=="table" then return tostring(r.UID or r.Uid or r.Id or r.UUID or r._id or r.Key or k) end return tostring(k) end
    local function readFe(timeout) timeout=timeout or 5 local done,ok,res=false,nil,nil task.spawn(function() ok,res=pcall(eggState.ReadFieldEggs); done=true end) local s=os.clock() while not done and os.clock()-s<timeout do task.wait(.05) end return ok,res end
    local function setStatus(text,hold) if app.statusLabel and app.statusLabel.Parent then app.statusLabel.Text=tostring(text) end app.statusUntil=os.clock()+(hold or 0) end
    local function fail(m) warn("[Potent] "..tostring(m)); setStatus(m,6); pcall(function() Win:Notify({Title="Egg Area",Content=tostring(m),Duration=3}) end) end
    local function windowActive() return not app.destroyed end
    local function setFS(s) app.activeState=s local l=app.activeUid and app.stateLabels[app.activeUid]; if l and l.Parent then l.Text=s or ""; l.Visible=s~=nil end end
    local AUTO_SPEED,RETURN_SPEED,CLIMB_SPEED,CRUISE_HEIGHT=260,280,60,20; local autoStop=nil
    local function cancelAF() app.flightId=app.flightId+1 autoBusy=false if autoStop then local f=autoStop; autoStop=nil; pcall(f) end if app.activeFlight then pcall(function() app.activeFlight:Disconnect() end); app.activeFlight=nil end local char=LP.Character local hrp=char and char:FindFirstChild("HumanoidRootPart"); if hrp then hrp.AssemblyLinearVelocity=Vector3.new(0,0,0) end if app.activeUid then setFS(nil); app.activeUid=nil end end
    local function heldEggActive()
        local pg=LP:FindFirstChild("PlayerGui"); local dg=pg and pg:FindFirstChild("DropHeldEgg")
        if not dg then return false end
        if dg:IsA("ScreenGui") and dg.Enabled then return true end
        if dg:IsA("GuiObject") and dg.Visible then return true end
        if dg:IsA("BoolValue") and dg.Value then return true end
        return false
    end
    -- BodyVelocity flight: rise ~20 studs, cruise at AUTO_SPEED (260 studs/s), then descend onto the target
    local function autoFly(hrp,hum,target,cur,abort,cruiseSpeed)
        local bv=Instance.new("BodyVelocity"); bv.MaxForce=Vector3.new(9e9,9e9,9e9); bv.P=12505; bv.Velocity=Vector3.zero; bv.Parent=hrp
        local bg=Instance.new("BodyGyro"); bg.MaxTorque=Vector3.new(9e9,9e9,9e9); bg.P=9e4; bg.CFrame=hrp.CFrame; bg.Parent=hrp
        local wasPlatform,wasRotate=hum.PlatformStand,hum.AutoRotate; hum.PlatformStand=true; hum.AutoRotate=false
        local stopped=false; local activeTween=nil; local aborted=false
        local function teardown()
            if stopped then return end; stopped=true
            if autoStop==teardown then autoStop=nil end
            if activeTween then pcall(function() activeTween:Cancel() end) end
            pcall(function() bv:Destroy() end); pcall(function() bg:Destroy() end)
            pcall(function() hum.PlatformStand=wasPlatform; hum.AutoRotate=wasRotate end)
            pcall(function() hrp.AssemblyLinearVelocity=Vector3.zero; hrp.AssemblyAngularVelocity=Vector3.zero end)
        end
        autoStop=teardown
        local function glide(toPos,spd)
            local deadline=os.clock()+math.max(3,(toPos-hrp.Position).Magnitude/spd*2+2)
            local reached=false
            while not stopped and cur() and hrp.Parent do
                if abort and abort() then aborted=true; break end
                local dt=RunService.Heartbeat:Wait()
                if stopped or not cur() or not hrp.Parent then break end
                local delta=toPos-hrp.Position; local dist=delta.Magnitude
                if dist<=1.5 then reached=true; break end
                if os.clock()>deadline then break end
                local dir=delta/dist
                bv.Velocity=dir*math.min(spd,dist/math.max(dt,1/120)) -- eases off so it never overshoots
                local flat=Vector3.new(dir.X,0,dir.Z)
                if flat.Magnitude>.01 then bg.CFrame=CFrame.lookAt(hrp.Position,hrp.Position+flat) end
            end
            bv.Velocity=Vector3.zero
            pcall(function() hrp.AssemblyLinearVelocity=Vector3.zero end)
            return reached and not stopped and cur()
        end
        local arrived=false
        pcall(function()
            local start=hrp.Position
            local cruiseY=math.max(start.Y,target.Y)+CRUISE_HEIGHT
            if not glide(Vector3.new(start.X,cruiseY,start.Z),CLIMB_SPEED) then return end   -- 1) slowly fly up
            if not glide(Vector3.new(target.X,cruiseY,target.Z),cruiseSpeed or AUTO_SPEED) then return end -- 2) cruise
            if not glide(target,CLIMB_SPEED) then return end                                  -- 3) slowly descend
            arrived=true
        end)
        teardown()
        return arrived,aborted
    end
    -- straight BodyVelocity flight at AUTO_SPEED toward the egg, re-aimed every frame from getAim()
    local APPROACH_ARRIVE=6
    local function approachFly(hrp,hum,getAim,cur)
        local bv=Instance.new("BodyVelocity"); bv.MaxForce=Vector3.new(9e9,9e9,9e9); bv.P=12505; bv.Velocity=Vector3.zero; bv.Parent=hrp
        local bg=Instance.new("BodyGyro"); bg.MaxTorque=Vector3.new(9e9,9e9,9e9); bg.P=9e4; bg.CFrame=hrp.CFrame; bg.Parent=hrp
        local wasPlatform,wasRotate=hum.PlatformStand,hum.AutoRotate; hum.PlatformStand=true; hum.AutoRotate=false
        local stopped=false
        local function teardown()
            if stopped then return end; stopped=true
            if autoStop==teardown then autoStop=nil end
            pcall(function() bv:Destroy() end); pcall(function() bg:Destroy() end)
            pcall(function() hum.PlatformStand=wasPlatform; hum.AutoRotate=wasRotate end)
            pcall(function() hrp.AssemblyLinearVelocity=Vector3.zero; hrp.AssemblyAngularVelocity=Vector3.zero end)
        end
        autoStop=teardown
        local arrived=false
        pcall(function()
            local deadline=os.clock()+math.max(6,(getAim()-hrp.Position).Magnitude/AUTO_SPEED*2+3)
            while not stopped and cur() and hrp.Parent do
                local dt=RunService.Heartbeat:Wait()
                if stopped or not cur() or not hrp.Parent then break end
                local delta=getAim()-hrp.Position; local dist=delta.Magnitude
                if dist<=APPROACH_ARRIVE then arrived=true; break end
                if os.clock()>deadline then break end
                local dir=delta/dist
                bv.Velocity=dir*math.min(AUTO_SPEED,dist/math.max(dt,1/120))
                local flat=Vector3.new(dir.X,0,dir.Z)
                if flat.Magnitude>.01 then bg.CFrame=CFrame.lookAt(hrp.Position,hrp.Position+flat) end
            end
        end)
        teardown()
        return arrived
    end
    local updateList; local EGG_OFFSET=Vector3.new(0,3,0)
    local function recPos(rec)
        if type(rec)~="table" then return nil end
        for _,k in ipairs({"BottomCFrame","Position","CFrame","Location","WorldPosition","PivotPosition","Pivot"}) do local v=rec[k]; local pos; if typeof(v)=="CFrame" then pos=v.Position elseif typeof(v)=="Vector3" then pos=v end; if pos and pos.Magnitude>=1 then if k=="BottomCFrame" then pos=pos+EGG_OFFSET end return pos end end
        for _,k in ipairs({"Part","Instance","Object","Egg","Model","ModelPart","Piece"}) do local v=rec[k]; if typeof(v)=="Instance" then local p=iPos(v); if p then return p end end end
        return nil
    end
    local function livePos(uid) if not okState then return nil end local ok,res=readFe(3) if not ok or type(res)~="table" or type(res.Records)~="table" then return nil end for k,r in pairs(res.Records) do if rUid(k,r)==uid then return recPos(r) end end return nil end
    local function resolveT(entry) local p=livePos(entry.uid); if p then return p end return recPos(entry.raw) end
    local function flyTo(entry)
        if app.activeUid==entry.uid then cancelAF(); return end
        cancelAF()
        if app.destroyed then return end
        if not app.mode then return fail("Turn on Instant or Auto first") end
        if app.mode=="auto" and isExecuting then return fail("Anti Chase is moving you, try again in a moment") end
        app.windowOpen=true
        local char=LP.Character; local hrp=char and char:FindFirstChild("HumanoidRootPart"); local hum=char and char:FindFirstChildOfClass("Humanoid")
        if not hrp or not hum then return fail("no character") end
        if hrp.Anchored then return fail("HRP anchored") end
        local target=resolveT(entry); if not target then fail("egg gone"); task.defer(function() updateList(true) end); return end
        local myId=app.flightId; local function cur() return app.flightId==myId and windowActive() end
        local auto=app.mode=="auto"
        if auto then autoBusy=true end
        app.activeUid=entry.uid; setFS(auto and "Flying…" or "Teleporting…")
        if not auto then pcall(function() hrp.AssemblyLinearVelocity=Vector3.zero; hrp.AssemblyAngularVelocity=Vector3.zero; hrp.CFrame=CFrame.new(target) end) end
        task.spawn(function()
            if auto then
                local aim=target; local approaching=true
                -- re-read the egg while flying, so the flight follows it if it has moved
                task.spawn(function() while approaching and cur() do task.wait(.4); if approaching and cur() then local p=livePos(entry.uid); if p then aim=p end end end end)
                local arrived=approachFly(hrp,hum,function() return aim end,cur)
                approaching=false
                if not arrived then if cur() then fail("Flight stopped before the egg"); cancelAF(); task.defer(function() updateList(true) end) end return end
            end
            task.wait(.1)
            if not cur() then return end
            pcall(function() hrp.AssemblyLinearVelocity=Vector3.zero; hrp.AssemblyAngularVelocity=Vector3.zero; hrp.CFrame=CFrame.new(target-Vector3.new(0,3,0)) end)
            task.wait(.15)
            if not cur() then return end
            pcall(function() local E=RP:FindFirstChild("Packages") and RP.Packages:FindFirstChild("Networking") and RP.Packages.Networking:FindFirstChild("RF/EggWorld/AskFieldEggCarry"); if E then E:InvokeServer({Uid=entry.uid}) end end)
            task.wait(.15)
            if not cur() then return end
            local pg=LP:FindFirstChild("PlayerGui"); local dg=pg and pg:FindFirstChild("DropHeldEgg"); local active=false
            if dg then if dg:IsA("ScreenGui") and dg.Enabled then active=true end if dg:IsA("GuiObject") and dg.Visible then active=true end if dg:IsA("BoolValue") and dg.Value then active=true end end
            if not active then cancelAF(); task.defer(function() updateList(true) end); return end
            if auto then
                setFS("Returning…")
                local okFly,lost=autoFly(hrp,hum,DROP_POS,cur,function() return not heldEggActive() end,RETURN_SPEED)
                if not okFly then if cur() then fail(lost and "Egg lost, flight stopped" or "Flight stopped before the drop spot"); cancelAF(); task.defer(function() updateList(true) end) end return end
                if not cur() then return end
            end
            setFS("Dropping…")
            pcall(function() hrp.AssemblyLinearVelocity=Vector3.zero; hrp.AssemblyAngularVelocity=Vector3.zero; hrp.CFrame=CFrame.new(DROP_POS) end)
            task.wait(.2); cancelAF(); task.defer(function() updateList(true) end)
        end)
        app.activeFlight=nil
    end
    local function collect()
        if not okState then return nil,"EggState not found" end
        local ok,res=readFe(5); if not ok or type(res)~="table" or type(res.Records)~="table" then return nil,"read failed" end
        local out={}
        for k,r in pairs(res.Records) do
            if type(r)=="table" and r.AssetCategory then
                local name=r.AssetCategory; local pi=okAssets and assets and assets.Directory and assets.Directory[name] or nil
                local disp=pi and (pi.DisplayName or name) or tostring(name); local scale=tonumber(r.AssetScale) or 1; local kg=0
                if okRecords and records and type(records.WeightKgForScale)=="function" then local okk,rr=pcall(records.WeightKgForScale,name,scale); if okk and tonumber(rr) then kg=tonumber(rr) end end
                table.insert(out,{uid=rUid(k,r),name=tostring(disp),rarityName=rarName(pi),rarityColor=rarColor(pi),scale=scale,income=getVal(pi,scale,r.Mutations),weight=kg,image=pImg(pi),raw=r})
            end
        end
        table.sort(out,function(a,b) if a.income==b.income then return a.weight>b.weight end return a.income>b.income end); return out
    end
    local function matches(e,q) if q=="" then return true end return string.find(string.lower(e.name),q,1,true)~=nil or string.find(string.lower(e.rarityName),q,1,true)~=nil end
    local function buildCard(egg,index)
        local card=new("Frame",{Name="EggCard_"..index,Size=UDim2.fromOffset(CARD_W,CARD_H),BackgroundColor3=Color3.fromRGB(25,25,30),BorderSizePixel=0,LayoutOrder=index,ClipsDescendants=true},app.scroll); round(card,8)
        local st=new("UIStroke",{Color=egg.rarityColor,Thickness=2},card)
        local bgI=new("ImageLabel",{Size=UDim2.new(1.5,0,1.5,0),Position=UDim2.new(-.25,0,-.25,0),BackgroundTransparency=1,Image="rbxassetid://135083906498742",ImageTransparency=.5,ScaleType=Enum.ScaleType.Crop,ZIndex=0},card)
        table.insert(app.rotating,bgI)
        new("ImageLabel",{ZIndex=2,Size=UDim2.new(1,-10,.52,0),Position=UDim2.fromOffset(5,5),BackgroundTransparency=1,Image=egg.image~="" and egg.image or "rbxassetid://0",ScaleType=Enum.ScaleType.Fit},card)
        new("TextLabel",{ZIndex=2,Size=UDim2.new(1,-10,0,18),Position=UDim2.new(0,5,.56,0),BackgroundTransparency=1,Text=egg.name,TextColor3=Color3.fromRGB(255,255,255),Font=Enum.Font.GothamBold,TextScaled=true},card)
        new("TextLabel",{ZIndex=2,Size=UDim2.new(1,-10,0,12),Position=UDim2.new(0,5,.66,0),BackgroundTransparency=1,Text=egg.rarityName,TextColor3=egg.rarityColor,Font=Enum.Font.GothamBold,TextScaled=true},card)
        new("TextLabel",{ZIndex=2,Size=UDim2.new(1,-10,0,14),Position=UDim2.new(0,5,.76,0),BackgroundTransparency=1,Text=string.format("x%.2f | %s",egg.scale,fmtW(egg.weight)),TextColor3=Color3.fromRGB(200,200,200),Font=Enum.Font.Gotham,TextScaled=true},card)
        new("TextLabel",{ZIndex=2,Size=UDim2.new(1,-10,0,18),Position=UDim2.new(0,5,.86,0),BackgroundTransparency=1,Text="$"..fmtN(egg.income).."/s",TextColor3=Color3.fromRGB(77,255,122),Font=Enum.Font.GothamBold,TextScaled=true},card)
        local stL=new("TextLabel",{ZIndex=4,Size=UDim2.new(1,-10,0,16),Position=UDim2.fromOffset(5,5),BackgroundColor3=Color3.fromRGB(0,0,0),BackgroundTransparency=.35,BorderSizePixel=0,Text="",TextColor3=Color3.fromRGB(120,90,255),Font=Enum.Font.GothamBold,TextSize=11,Visible=false},card); round(stL,4)
        app.stateLabels[egg.uid]=stL
        if app.activeUid==egg.uid and app.activeState then stL.Text=app.activeState; stL.Visible=true end
        local btn=new("TextButton",{ZIndex=3,Size=UDim2.fromScale(1,1),BackgroundTransparency=1,Text=""},card)
        btn.MouseButton1Click:Connect(function() flyTo(egg) end)
    end
    updateList=function(force)
        if app.destroyed or not app.scroll or not app.scroll.Parent then return end
        if app.updating then app.pendingForce=app.pendingForce or force; return end
        app.updating=true
        local ok,err=pcall(function()
            if app.signature=="" and os.clock()>=app.statusUntil then setStatus("reading field eggs…") end
            local entries,rerr=collect(); if not entries then setStatus(rerr or "read failed",8); return end
            local filtered={}; for _,e in ipairs(entries) do if matches(e,app.query) then table.insert(filtered,e) end end
            local shown=math.min(#filtered,MAX_CARDS); local parts={app.query,tostring(#entries)}; for i=1,shown do parts[#parts+1]=filtered[i].uid end
            local sig=table.concat(parts,"|")
            if not force and sig==app.signature then if os.clock()>=app.statusUntil then setStatus(string.format("showing %d / %d • tap a card to teleport",shown,#entries)) end return end
            app.signature=sig
            for _,ch in ipairs(app.scroll:GetChildren()) do if ch:IsA("Frame") or ch:IsA("TextLabel") then ch:Destroy() end end
            app.stateLabels={}
            if #filtered==0 then new("TextLabel",{Size=UDim2.new(1,0,0,40),BackgroundTransparency=1,Text=app.query~="" and "No eggs match search" or "No eggs in area",TextColor3=Color3.fromRGB(150,150,150),Font=Enum.Font.GothamBold,TextSize=13},app.scroll)
            else for i=1,shown do buildCard(filtered[i],i) end end
            if os.clock()>=app.statusUntil then setStatus(string.format("showing %d / %d • tap a card to teleport",shown,#entries)) end
        end)
        if not ok then setStatus("update failed: "..tostring(err),8) end
        app.updating=false
        if app.pendingForce then app.pendingForce=false; task.defer(function() updateList(true) end) end
    end
    local modeInstant,modeAuto
    local function setMode(m) app.mode=m; local other; if m=="auto" then other=modeInstant else other=modeAuto end; if other and other.Set then pcall(function() other:Set(false) end) end end
    modeInstant=EggAreaTab:Toggle({Title="Instant",Desc="Teleport to the egg and grab it when you tap a card",Default=true,Callback=function(on) if on then setMode("instant") elseif app.mode=="instant" then app.mode=nil end end})
    modeAuto=EggAreaTab:Toggle({Title="Auto",Desc="Fly to the egg with BodyVelocity, then grab it",Default=false,Callback=function(on) if on then setMode("auto") elseif app.mode=="auto" then app.mode=nil end end})
    local container=EggAreaTab:Custom(420)
    container.Size=UDim2.new(1,0,0,0); container.AutomaticSize=Enum.AutomaticSize.Y; app.wrapper=container
    new("UIListLayout",{Padding=UDim.new(0,6),SortOrder=Enum.SortOrder.LayoutOrder},container)
    local sFrame=new("Frame",{LayoutOrder=1,Size=UDim2.new(1,0,0,28),BackgroundColor3=Color3.fromRGB(35,35,45),BorderSizePixel=0},container); round(sFrame,6)
    new("TextLabel",{Size=UDim2.new(0,28,1,0),Position=UDim2.fromOffset(4,0),BackgroundTransparency=1,Text="🔍",TextColor3=Color3.fromRGB(150,150,160),Font=Enum.Font.GothamBold,TextSize=14},sFrame)
    local sBox=new("TextBox",{Size=UDim2.new(1,-36,1,0),Position=UDim2.fromOffset(32,0),BackgroundTransparency=1,Text="",PlaceholderText="Search name / rarity...",PlaceholderColor3=Color3.fromRGB(120,120,130),TextColor3=Color3.fromRGB(255,255,255),Font=Enum.Font.Gotham,TextSize=13,TextXAlignment=Enum.TextXAlignment.Left,ClearTextOnFocus=false},sFrame)
    app.searchBox=sBox
    local sc=new("Frame",{LayoutOrder=3,Size=UDim2.new(1,0,0,0),AutomaticSize=Enum.AutomaticSize.Y,BackgroundTransparency=1,BorderSizePixel=0},container)
    app.scroll=sc
    new("UIPadding",{PaddingTop=UDim.new(0,4),PaddingLeft=UDim.new(0,4),PaddingRight=UDim.new(0,8),PaddingBottom=UDim.new(0,6)},sc)
    new("UIGridLayout",{CellSize=UDim2.fromOffset(CARD_W,CARD_H),CellPadding=UDim2.fromOffset(8,8),SortOrder=Enum.SortOrder.LayoutOrder,HorizontalAlignment=Enum.HorizontalAlignment.Center},sc)
    local stLbl=new("TextLabel",{LayoutOrder=2,Size=UDim2.new(1,0,0,18),BackgroundTransparency=1,Text="loading…",TextColor3=Color3.fromRGB(150,158,172),Font=Enum.Font.Gotham,TextSize=11,TextXAlignment=Enum.TextXAlignment.Left},container)
    app.statusLabel=stLbl
    table.insert(app.conns,RunService.Heartbeat:Connect(function(dt) for i=#app.rotating,1,-1 do local ri=app.rotating[i]; if ri and ri.Parent then ri.Rotation=(ri.Rotation+ROT_SPEED*dt)%360 else table.remove(app.rotating,i) end end end))
    table.insert(app.conns,sBox:GetPropertyChangedSignal("Text"):Connect(function() app.query=string.lower(sBox.Text or ""); updateList(true) end))
    task.spawn(function() while container.Parent and not app.destroyed do updateList(false); task.wait(REFRESH_INTERVAL) end end)
    app.shutdown=function() app.destroyed=true; cancelAF(); for _,c in ipairs(app.conns) do pcall(function() c:Disconnect() end) end app.conns={}; if container then pcall(function() container:Destroy() end) end end
end

--// ============================================================
--// MISC TAB
--// ============================================================
local Fly={}
do
    local enabled=false; local speedValue=20; local SPEED_UNIT=5; local bodyGyro,bodyVel,heartConn,humBackup,toggleUI,flyUiUpdating=nil,nil,nil,nil,nil,false
    local function getHRP() local char=Players.LocalPlayer.Character; if not char then return nil,nil end return char:FindFirstChild("HumanoidRootPart"),char:FindFirstChildOfClass("Humanoid") end
    local function stop()
        if bodyGyro then bodyGyro:Destroy(); bodyGyro=nil end
        if bodyVel then bodyVel:Destroy(); bodyVel=nil end
        if heartConn then heartConn:Disconnect(); heartConn=nil end
        local _,hum=getHRP(); if hum and humBackup then pcall(function() hum.PlatformStand=humBackup.platform; hum.WalkSpeed=humBackup.walk; hum.JumpPower=humBackup.jump; hum.AutoRotate=humBackup.rotate end) end
        humBackup=nil
    end
    local function start()
        stop(); local hrp,hum=getHRP(); if not hrp then return end
        if hum then humBackup={platform=hum.PlatformStand,walk=hum.WalkSpeed,jump=hum.JumpPower,rotate=hum.AutoRotate}; hum.PlatformStand=true; hum.WalkSpeed=0; hum.JumpPower=0; hum.AutoRotate=false end
        bodyGyro=Instance.new("BodyGyro"); bodyGyro.P=9e4; bodyGyro.MaxTorque=Vector3.new(9e9,9e9,9e9); bodyGyro.CFrame=hrp.CFrame; bodyGyro.Parent=hrp
        bodyVel=Instance.new("BodyVelocity"); bodyVel.velocity=Vector3.new(0,.1,0); bodyVel.MaxForce=Vector3.new(9e9,9e9,9e9); bodyVel.P=12505; bodyVel.Parent=hrp
        heartConn=RunService.Heartbeat:Connect(function()
            if not enabled or not hrp or not hrp.Parent then return end
            if autoBusy then if bodyVel then bodyVel.MaxForce=Vector3.zero end if bodyGyro then bodyGyro.MaxTorque=Vector3.zero end return end -- Auto is flying: Fly steps aside
            if bodyVel then bodyVel.MaxForce=Vector3.new(9e9,9e9,9e9) end if bodyGyro then bodyGyro.MaxTorque=Vector3.new(9e9,9e9,9e9) end
            local cam=Workspace.CurrentCamera; local mv=Vector3.zero
            if UserInputService:IsKeyDown(Enum.KeyCode.W) then mv=mv+cam.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then mv=mv-cam.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then mv=mv-cam.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then mv=mv+cam.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then mv=mv+Vector3.new(0,1,0) end
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) or UserInputService:IsKeyDown(Enum.KeyCode.RightShift) then mv=mv-Vector3.new(0,1,0) end
            if mv.Magnitude>0 then mv=mv.Unit end
            bodyGyro.CFrame=cam.CFrame; bodyVel.velocity=mv*(speedValue*SPEED_UNIT)
        end)
    end
    Fly.SetEnabled=function(v) v=not not v; if v==enabled then return end enabled=v; if enabled then start() else stop() end if toggleUI and not flyUiUpdating then flyUiUpdating=true; pcall(function() if toggleUI.Set then toggleUI:Set(enabled) end end); flyUiUpdating=false end end
    Fly.SetSpeed=function(v) speedValue=math.clamp(tonumber(v) or 20,1,100) end
    Fly.AttachToggle=function(t) toggleUI=t end
    UserInputService.InputBegan:Connect(function(input,gp) if gp or UserInputService:GetFocusedTextBox() then return end if input.KeyCode==Enum.KeyCode.F then Fly.SetEnabled(not enabled) end end)
end
local flyToggle=MiscTab:Toggle({Title="Fly",Desc="WASD · Space up · Shift down · F to toggle",Default=false,Callback=function(s) Fly.SetEnabled(s) end})
Fly.AttachToggle(flyToggle)
MiscTab:Slider({Title="Fly Speed",Desc="1 = slow · 100 = fast",Min=1,Max=100,Default=20,Callback=function(v) Fly.SetSpeed(v) end})
local adEnabled=false
local AC={}
local adHum,adOrig,charConn=nil,nil,nil
local function track(c) if c then table.insert(AC,c) end return c end
local function clearAll() for _,c in ipairs(AC) do pcall(function() c:Disconnect() end) end AC={} end
local function safe(fn,...) local ok,e=pcall(fn,...); if not ok then warn("[AntiDeath] "..tostring(e)) end return ok end
-- Works on the character's real Humanoid. The old version swapped in a cloned Humanoid, which left Roblox's
-- movement controls, the Animate script and the game's own scripts (treadmill included) holding a destroyed one.
local function Protect(h)
    if not h then return end
    clearAll()
    local deadVal=nil; local okDead,deadOn=pcall(function() return h:GetStateEnabled(Enum.HumanoidStateType.Dead) end)
    if okDead then deadVal=deadOn end
    adHum=h; adOrig={bj=h.BreakJointsOnDeath, rn=h.RequiresNeck, dead=deadVal}
    safe(function() h.BreakJointsOnDeath=false end)
    safe(function() h.RequiresNeck=false end)
    safe(function() h:SetStateEnabled(Enum.HumanoidStateType.Dead,false) end)
    local function refill()
        if adEnabled and h.Parent and h.Health<h.MaxHealth then safe(function() h.Health=h.MaxHealth end) end
    end
    track(h.HealthChanged:Connect(refill))
    track(h.Died:Connect(refill))
    local last=0
    track(RunService.Heartbeat:Connect(function()
        if not adEnabled or not h.Parent then return end
        local now=os.clock(); if now-last<.2 then return end; last=now
        safe(function() if h:GetStateEnabled(Enum.HumanoidStateType.Dead) then h:SetStateEnabled(Enum.HumanoidStateType.Dead,false) end end)
        refill()
    end))
end
local function ADEnable()
    adEnabled=true
    if charConn then pcall(function() charConn:Disconnect() end) end
    charConn=Players.LocalPlayer.CharacterAdded:Connect(function(c)
        if not adEnabled then return end
        task.spawn(function() local h=c:WaitForChild("Humanoid",10); if h and adEnabled then Protect(h) end end)
    end)
    task.spawn(function() local c=Players.LocalPlayer.Character; local h=c and c:FindFirstChildOfClass("Humanoid"); if h and adEnabled then Protect(h) end end)
end
local function ADDisable()
    adEnabled=false; clearAll()
    if charConn then pcall(function() charConn:Disconnect() end); charConn=nil end
    local h,o=adHum,adOrig
    if h and o then
        if o.bj~=nil then safe(function() h.BreakJointsOnDeath=o.bj end) end
        if o.rn~=nil then safe(function() h.RequiresNeck=o.rn end) end
        if o.dead~=nil then safe(function() h:SetStateEnabled(Enum.HumanoidStateType.Dead,o.dead) end) end
    end
    adHum,adOrig=nil,nil
end
MiscTab:Toggle({Title="Anti Death",Desc="Don't use Treadmill once enabled",Default=false,Callback=function(s) adEnabled=s; if s then ADEnable() else ADDisable() end end})
MiscTab:Slider({Title="WalkSpeed",Desc="Character walking speed",Min=0,Max=1000,Default=16,Callback=function(v) pcall(function() local c=Players.LocalPlayer.Character; if c then local h=c:FindFirstChildOfClass("Humanoid"); if h then h.WalkSpeed=v end end end) end})

--// ============================================================
--// SETTINGS TAB
--// ============================================================
local THUMB_GREEN=Color3.fromRGB(48,255,106)
local function thumbDot(p,x,y,col,s) local f=new("Frame",{AnchorPoint=Vector2.new(.5,.5),Position=UDim2.fromOffset(x,y),Size=UDim2.fromOffset(s,s),BackgroundColor3=col,BorderSizePixel=0},p); round(f,999); return f end
local function thumbRing(p,w,h,col,tr,th)
    local f=new("Frame",{AnchorPoint=Vector2.new(.5,.5),Position=UDim2.fromOffset(32,15),Size=UDim2.fromOffset(w,h),BackgroundTransparency=1,BorderSizePixel=0},p); round(f,math.floor(h/2))
    new("UIStroke",{Color=col,Thickness=th or 2,Transparency=tr or .3,ApplyStrokeMode=Enum.ApplyStrokeMode.Border},f); return f
end
local THUMB_DECOR={
    ["Halo"]=function(th) thumbRing(th,46,19,THUMB_GREEN,.4,2) end,
    ["Rune Ring"]=function(th) local a=thumbDot(th,9,6,THUMB_GREEN,4); a.Rotation=45; local b=thumbDot(th,55,24,THUMB_GREEN,4); b.Rotation=45 end,
    ["Flame"]=function(th) thumbDot(th,32,4,Color3.fromRGB(255,122,28),5); thumbRing(th,46,19,Color3.fromRGB(255,122,28),.6,3) end,
    ["Lightning"]=function(th) new("Frame",{Position=UDim2.fromOffset(8,6),Size=UDim2.fromOffset(2,9),BackgroundColor3=Color3.fromRGB(40,200,255),BorderSizePixel=0},th); new("Frame",{Position=UDim2.fromOffset(54,16),Size=UDim2.fromOffset(2,9),BackgroundColor3=Color3.fromRGB(40,200,255),BorderSizePixel=0},th) end,
    ["Smoke"]=function(th) thumbDot(th,10,22,Color3.fromRGB(130,90,255),14) end,
    ["Sonar Rings"]=function(th) thumbRing(th,54,26,THUMB_GREEN,.5,1) end,
    ["Orbiting Orbs"]=function(th) thumbDot(th,9,6,Color3.fromRGB(40,200,255),5); thumbDot(th,55,24,THUMB_GREEN,5) end,
    ["Glitch"]=function(th) thumbRing(th,42,16,Color3.fromRGB(40,200,255),.2,1); thumbRing(th,40,14,Color3.fromRGB(255,59,210),.5,1) end,
    ["Sparkles"]=function(th) thumbDot(th,10,6,Color3.fromRGB(255,226,122),4); thumbDot(th,54,24,Color3.fromRGB(255,226,122),4) end,
    ["Aurora"]=function(th) thumbDot(th,12,15,THUMB_GREEN,30); thumbDot(th,52,15,Color3.fromRGB(130,90,255),30) end,
    ["Blood Drip"]=function(th) thumbRing(th,46,19,Color3.fromRGB(255,45,45),.4,2); thumbDot(th,32,27,Color3.fromRGB(196,13,13),3) end,
    ["Matrix Rain"]=function(th) new("TextLabel",{BackgroundTransparency=1,Text="01",TextColor3=THUMB_GREEN,Font=Enum.Font.Code,TextSize=9,Position=UDim2.fromOffset(4,1),Size=UDim2.fromOffset(20,10)},th); new("TextLabel",{BackgroundTransparency=1,Text="<>",TextColor3=THUMB_GREEN,Font=Enum.Font.Code,TextSize=9,Position=UDim2.fromOffset(40,17),Size=UDim2.fromOffset(20,10)},th) end,
    ["Fireflies"]=function(th) thumbDot(th,12,8,THUMB_GREEN,3); thumbDot(th,52,22,THUMB_GREEN,3); thumbDot(th,46,6,THUMB_GREEN,3) end,
    ["Frost"]=function(th) thumbRing(th,46,19,Color3.fromRGB(191,239,255),.5,2); thumbDot(th,10,22,Color3.fromRGB(232,248,255),3) end,
    ["Sunburst"]=function(th) thumbDot(th,6,15,Color3.fromRGB(255,210,74),3); thumbDot(th,58,15,Color3.fromRGB(255,210,74),3); thumbDot(th,32,3,Color3.fromRGB(255,210,74),3); thumbDot(th,32,27,Color3.fromRGB(255,210,74),3) end,
    ["Embers"]=function(th) thumbDot(th,10,25,Color3.fromRGB(255,138,42),3); thumbDot(th,54,5,Color3.fromRGB(255,138,42),3) end,
    ["Shadow"]=function(th) thumbDot(th,8,15,Color3.fromRGB(4,4,6),14); thumbRing(th,14,14,Color3.fromRGB(122,76,255),.2,1) end,
    ["Comet Trail"]=function(th) thumbDot(th,5,15,Color3.fromRGB(255,90,200),5); thumbDot(th,12,15,Color3.fromRGB(255,90,200),2); thumbDot(th,58,15,Color3.fromRGB(255,255,255),5) end,
    ["Gravity Pull"]=function(th) thumbDot(th,6,6,Color3.fromRGB(40,200,255),3); thumbDot(th,58,24,Color3.fromRGB(40,200,255),3); thumbDot(th,52,5,Color3.fromRGB(40,200,255),3) end,
}
local function drawThumb(th,name)
    local pill=new("Frame",{AnchorPoint=Vector2.new(.5,.5),Position=UDim2.fromOffset(32,15),Size=UDim2.fromOffset(34,12),BackgroundColor3=Color3.fromRGB(14,14,16),BorderSizePixel=0,ZIndex=3},th); round(pill,6)
    local ps=new("UIStroke",{Color=THUMB_GREEN,Thickness=1},pill)
    if THUMB_DECOR[name] then THUMB_DECOR[name](th) end
    return function(t) ps.Transparency=.2+.5*(.5+.5*math.sin(t*2.5)) end
end

SettingsTab:Toggle({Title="Intro Sound",Desc="Play sounds during the intro",Default=true,Callback=function(v) INTRO_SOUND.Enabled=v end})

local AuraPage=SettingsTab:SubPage({Title="Floating Aura",Desc="Glow and effects around the pill"})
AuraPage:Section({Title="Pill Aura"})
AuraPage:Toggle({Title="Aura Effect",Desc="Glow around the pill",Default=true,Callback=function(v) AURA.Enabled=v end})
AuraPage:Dropdown({Title="Aura Color",Values={"Green","Violet","Blood","Ice","Pink","White"},Default="Green",Callback=function(name) AURA.Color=AURA_COLORS[name] or AURA.Color end})
AuraPage:StylePicker({Title="Aura Style",Values=AURA_STYLE_NAMES,Default="Matrix Rain",Thumb=drawThumb,Callback=function(name) AURA.Style=name end})
AuraPage:Slider({Title="Intensity",Desc="How strong the glow is",Min=10,Max=100,Default=70,Callback=function(v) AURA.Intensity=v/100 end})

local WindowAuraPage=SettingsTab:SubPage({Title="Window Aura",Desc="Effects around the main window"})
WindowAuraPage:Section({Title="Main Window Aura"})
WindowAuraPage:Toggle({Title="Window Aura",Desc="Show an aura around the main window",Default=false,Callback=function(v) WIN_AURA.Enabled=v end})
WindowAuraPage:StylePicker({Title="Aura Style",Values=AURA_STYLE_NAMES,Default="Matrix Rain",Thumb=drawThumb,Callback=function(name) WIN_AURA.Style=name end})
WindowAuraPage:Dropdown({Title="Aura Color",Values={"Green","Violet","Blood","Ice","Pink","White"},Default="Green",Callback=function(name) WIN_AURA.Color=AURA_COLORS[name] or WIN_AURA.Color end})
WindowAuraPage:Slider({Title="Intensity",Desc="How strong the glow is",Min=10,Max=100,Default=70,Callback=function(v) WIN_AURA.Intensity=v/100 end})

--// ============================================================
--// BOOT
--// ============================================================
finishIntro(function(dur) Win:Open(dur) end)
print("[Stean An Egg] loaded")
