import React, { useState, useEffect } from 'react';
import {
  Package, MapPin, Truck, User, Search, Zap, Clock, ShieldCheck,
  Bell, Smartphone, Navigation, Store, Check, Star, Phone, MessageSquare,
  CheckCircle2, Globe, ExternalLink
} from 'lucide-react';

export default function App() {
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const [activeTab, setActiveTab] = useState('home');
  const [deliveryStatus, setDeliveryStatus] = useState('idle'); // idle, out_for_delivery, delivered
  const [userData, setUserData] = useState({ name: 'User', address: 'Loading...' });

  return (
    <div className="min-h-screen bg-gray-100 flex items-center justify-center p-0 md:p-4 font-sans">
      <div className="w-full h-screen md:h-[850px] max-w-md bg-slate-50 md:rounded-[2.5rem] md:shadow-2xl overflow-hidden flex flex-col relative border-x-4 border-y-8 border-slate-900 md:border-slate-800">

        {!isAuthenticated ? (
          <Onboarding onComplete={(data) => {
            setUserData({ name: data.name || 'Alex', address: data.address || 'Current Location' });
            setIsAuthenticated(true);
          }} />
        ) : (
          <>
            <header className="bg-slate-900 text-white p-5 rounded-b-3xl shadow-md z-10">
              <div className="flex justify-between items-start mb-2">
                <div className="flex flex-col gap-1">
                  <div className="flex items-center gap-2">
                    <div className="bg-orange-500 p-1.5 rounded-lg"><Zap size={18} className="fill-white" /></div>
                    <div className="flex flex-col">
                      <h1 className="text-xl font-black tracking-widest leading-none">MINNEX</h1>
                      <span className="text-[10px] text-orange-400 font-bold tracking-tighter">minnex.in</span>
                    </div>
                  </div>
                  <div className="flex items-center gap-1.5 text-slate-300 text-xs mt-2 bg-slate-800/50 p-1.5 rounded-md w-max max-w-[200px]">
                    <MapPin size={12} className="text-orange-500 shrink-0" />
                    <span className="truncate font-medium">{userData.address}</span>
                  </div>
                </div>
                <div className="flex gap-2">
                  <button className="p-2 bg-white/10 rounded-full hover:bg-white/20 transition">
                    <Bell size={20} />
                  </button>
                </div>
              </div>
            </header>

            <main className="flex-1 overflow-y-auto pb-24 hide-scrollbar">
              {activeTab === 'home' && <HomeTab onOrderPlaced={() => {
                setActiveTab('track');
                setDeliveryStatus('out_for_delivery');
              }} />}
              
              {activeTab === 'track' && (
                <TrackTab 
                  status={deliveryStatus} 
                  onDelivered={() => setDeliveryStatus('delivered')}
                  onReset={() => {
                    setDeliveryStatus('idle');
                    setActiveTab('home');
                  }}
                />
              )}
              
              {activeTab === 'profile' && <ProfileTab userName={userData.name} />}
            </main>

            <nav className="absolute bottom-0 w-full bg-white border-t border-slate-200 px-6 py-4 flex justify-between items-center pb-8 md:pb-4 rounded-t-3xl z-20 shadow-[0_-10px_40px_rgba(0,0,0,0.05)]">
              <NavItem icon={<Store />} label="Shops" isActive={activeTab === 'home'} onClick={() => setActiveTab('home')} />
              <NavItem icon={<MapPin />} label="Live Map" isActive={activeTab === 'track'} onClick={() => setActiveTab('track')} />
              <NavItem icon={<User />} label="Profile" isActive={activeTab === 'profile'} onClick={() => setActiveTab('profile')} />
            </nav>
          </>
        )}
      </div>
      <style dangerouslySetInnerHTML={{__html: `
        .hide-scrollbar::-webkit-scrollbar { display: none; }
        .hide-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
      `}} />
    </div>
  );
}

// --- HOME / SHOP SEARCH COMPONENT ---
function HomeTab({ onOrderPlaced }) {
  const [searchQuery, setSearchQuery] = useState('');
  const [results, setResults] = useState(null);

  const handleSearch = (e) => {
    e.preventDefault();
    setResults([
      { id: 1, name: "City Supermarket", rating: 4.8, distance: "0.4 mi", price: "$12.99" },
      { id: 2, name: "Corner Convenience", rating: 4.2, distance: "1.2 mi", price: "$14.50" },
      { id: 3, name: "FreshMart Local", rating: 3.9, distance: "2.5 mi", price: "$11.00" }
    ]);
  };

  return (
    <div className="p-5 space-y-6 animate-in fade-in slide-in-from-bottom-2">
      <div className="bg-white p-4 rounded-2xl shadow-sm border border-slate-100">
        <form onSubmit={handleSearch} className="flex bg-slate-50 rounded-xl border border-slate-200 focus-within:border-orange-500 overflow-hidden transition-all">
          <input 
            className="flex-1 bg-transparent p-3 outline-none text-sm" 
            placeholder="Search on minnex.in..."
            value={searchQuery}
            onChange={(e) => setSearchQuery(e.target.value)}
          />
          <button type="submit" className="bg-orange-500 text-white px-4 hover:bg-orange-600 transition">
            <Search size={18} />
          </button>
        </form>
      </div>

      {!results ? (
        <div className="py-10 text-center">
            <div className="w-16 h-16 bg-slate-100 rounded-full flex items-center justify-center mx-auto mb-4 text-slate-300">
                <Store size={32} />
            </div>
            <p className="text-slate-400 font-medium">Order anything via minnex.in</p>
        </div>
      ) : (
        <div className="space-y-4 animate-in fade-in">
          <h2 className="font-bold text-slate-800 px-1">Nearby Shops</h2>
          {results.map(shop => (
            <div key={shop.id} className="bg-white p-4 rounded-2xl border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
              <div className="flex justify-between items-start">
                <div>
                  <h4 className="font-bold text-slate-900">{shop.name}</h4>
                  <div className="flex items-center gap-1 mt-1">
                    <Star size={14} className="text-orange-500 fill-orange-500" />
                    <span className="text-xs font-bold text-slate-700">{shop.rating}</span>
                    <span className="text-xs text-slate-400 ml-1">• {shop.distance}</span>
                  </div>
                </div>
                <span className="font-black text-orange-600">{shop.price}</span>
              </div>
              <button 
                onClick={onOrderPlaced}
                className="w-full mt-4 bg-slate-900 text-white py-3 rounded-xl font-bold text-sm hover:bg-slate-800 active:scale-[0.98] transition"
              >
                Book via MINNEX.IN
              </button>
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

// --- TRACKING & AGENT COMPONENT ---
function TrackTab({ status, onDelivered, onReset }) {
  const [timeLeft, setTimeLeft] = useState(120); // 2 minutes in seconds
  const [showRating, setShowRating] = useState(false);

  useEffect(() => {
    let timer;
    if (status === 'out_for_delivery' && timeLeft > 0) {
      timer = setInterval(() => setTimeLeft(prev => prev - 1), 1000);
    } else if (timeLeft === 0 && status === 'out_for_delivery') {
      onDelivered();
      setShowRating(true);
    }
    return () => clearInterval(timer);
  }, [status, timeLeft, onDelivered]);

  const formatTime = (seconds) => {
    const mins = Math.floor(seconds / 60);
    const secs = seconds % 60;
    return `${mins}:${secs.toString().padStart(2, '0')}`;
  };

  if (status === 'idle') {
    return (
      <div className="flex flex-col items-center justify-center h-[60vh] text-center p-10 animate-in fade-in">
        <div className="w-20 h-20 bg-slate-100 rounded-full flex items-center justify-center mb-4">
            <Package size={40} className="text-slate-300" />
        </div>
        <h3 className="font-bold text-slate-800 mb-1">No Active Orders</h3>
        <p className="text-slate-500 text-sm">Visit <span className="text-orange-500 font-bold">minnex.in</span> to start shopping.</p>
      </div>
    );
  }

  return (
    <div className="p-0 animate-in fade-in flex flex-col h-full">
      {/* Real-time Map Simulation */}
      <div className="h-72 bg-slate-200 relative overflow-hidden flex-shrink-0">
        <div className="absolute inset-0 bg-slate-300">
           <div className="w-full h-full opacity-40 bg-[radial-gradient(#94a3b8_1px,transparent_1px)] [background-size:20px_20px]"></div>
        </div>
        
        <svg className="absolute inset-0 w-full h-full pointer-events-none">
            <path d="M 50 200 Q 150 100 250 180" fill="none" stroke="#f97316" strokeWidth="4" strokeDasharray="8 4" className="opacity-30" />
        </svg>

        <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2">
          <div className="relative">
            <div className="absolute -inset-6 bg-orange-500/20 rounded-full animate-ping"></div>
            <div className="bg-orange-500 p-3 rounded-full shadow-xl relative z-10 border-2 border-white">
              <Truck size={24} className="text-white" />
            </div>
          </div>
        </div>

        <div className="absolute bottom-10 left-1/2 -translate-x-1/2 bg-white px-4 py-2 rounded-2xl shadow-lg flex items-center gap-2 border border-slate-100 whitespace-nowrap">
          <Clock size={16} className="text-orange-500" />
          <span className="text-xs font-black text-slate-900">Arriving in {formatTime(timeLeft)}</span>
        </div>
      </div>

      <div className="flex-1 p-5 -mt-8 bg-slate-50 rounded-t-[2.5rem] relative z-20 space-y-4 shadow-[0_-20px_50px_rgba(0,0,0,0.1)]">
        <div className="bg-white p-4 rounded-2xl shadow-sm border border-slate-100 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="relative">
                <img 
                  src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?auto=format&fit=crop&q=80&w=100&h=100" 
                  className="w-14 h-14 rounded-2xl object-cover border-2 border-orange-100" 
                  alt="Agent" 
                />
                <div className="absolute -bottom-1 -right-1 bg-green-500 w-4 h-4 rounded-full border-2 border-white"></div>
            </div>
            <div>
              <p className="text-[10px] font-bold text-slate-400 uppercase tracking-widest">MINNEX HERO</p>
              <h3 className="font-bold text-slate-900">Marcus Wright</h3>
              <div className="flex items-center gap-1">
                 <Star size={10} className="fill-orange-500 text-orange-500" />
                 <span className="text-[10px] font-bold text-slate-700">Official Partner @ minnex.in</span>
              </div>
            </div>
          </div>
          <div className="flex gap-2">
            <button className="p-3 bg-orange-100 text-orange-600 rounded-xl hover:bg-orange-200 transition"><Phone size={20} /></button>
            <button className="p-3 bg-slate-100 text-slate-600 rounded-xl hover:bg-slate-200 transition"><MessageSquare size={20} /></button>
          </div>
        </div>

        <div className="bg-white p-4 rounded-2xl shadow-sm border border-slate-100">
            <div className="flex items-center gap-3">
                <div className="w-10 h-10 bg-emerald-100 rounded-full flex items-center justify-center text-emerald-600">
                    <CheckCircle2 size={20} />
                </div>
                <div>
                    <p className="text-sm font-bold text-slate-900">Verified by minnex.in</p>
                    <p className="text-xs text-slate-400">Your secure delivery is on its way.</p>
                </div>
            </div>
        </div>

        {showRating && (
          <div className="fixed inset-x-0 bottom-0 p-5 z-50 animate-in slide-in-from-bottom-full duration-500">
            <div className="bg-slate-900 p-8 rounded-t-[3rem] shadow-2xl text-center">
                <div className="w-16 h-16 bg-orange-500 rounded-full flex items-center justify-center mx-auto mb-4 border-4 border-slate-800">
                    <Check size={32} className="text-white" />
                </div>
                <h3 className="text-white font-bold text-xl">Order Delivered!</h3>
                <p className="text-slate-400 text-sm mb-6">Enjoy your fresh items from minnex.in!</p>
                <div className="flex justify-center gap-3 mb-8">
                  {[1, 2, 3, 4, 5].map(star => (
                    <button key={star} className="text-orange-500 hover:scale-110 transition-transform">
                        <Star size={32} className={star <= 4 ? "fill-orange-500" : "text-slate-700"} />
                    </button>
                  ))}
                </div>
                <button 
                  onClick={onReset}
                  className="w-full bg-orange-500 text-white font-black py-4 rounded-2xl shadow-lg shadow-orange-500/20 active:scale-95 transition"
                >
                  Return to Home
                </button>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}

// --- HELPER COMPONENTS ---
function NavItem({ icon, label, isActive, onClick }) {
  return (
    <button onClick={onClick} className="flex flex-col items-center gap-1 group">
      <div className={`p-2 rounded-xl transition-all duration-300 ${isActive ? 'bg-orange-500 text-white scale-110 shadow-lg shadow-orange-500/30' : 'text-slate-400'}`}>
        {React.cloneElement(icon, { size: 22 })}
      </div>
      <span className={`text-[10px] font-bold ${isActive ? 'text-slate-900' : 'text-slate-400'}`}>{label}</span>
    </button>
  );
}

function Onboarding({ onComplete }) {
  return (
    <div className="flex-1 flex flex-col items-center justify-center p-8 bg-slate-900 text-white text-center">
      <div className="bg-orange-500 p-4 rounded-[2rem] mb-6 shadow-xl shadow-orange-500/20">
        <Zap size={64} className="text-white fill-white" />
      </div>
      <h2 className="text-4xl font-black mb-1 tracking-tighter">MINNEX</h2>
      <p className="text-orange-400 font-bold mb-4 tracking-widest text-sm underline decoration-2 underline-offset-4">MINNEX.IN</p>
      <p className="text-slate-400 font-medium mb-12">The future of local deliveries is here.</p>
      
      <div className="w-full space-y-4">
          <button 
            onClick={() => onComplete({ name: 'Alex Carter', address: '123 Tech Avenue, NY' })}
            className="bg-orange-500 text-white px-8 py-5 rounded-2xl font-black w-full shadow-lg shadow-orange-500/20 active:scale-[0.98] transition flex items-center justify-center gap-2"
          >
            Order Now <Navigation size={20} />
          </button>
          <div className="flex items-center justify-center gap-4 pt-4 opacity-50">
             <div className="h-px w-8 bg-slate-700"></div>
             <p className="text-[10px] font-bold uppercase tracking-widest">Official Platform</p>
             <div className="h-px w-8 bg-slate-700"></div>
          </div>
      </div>
    </div>
  );
}

function ProfileTab({ userName }) {
  return (
    <div className="p-5 animate-in fade-in slide-in-from-bottom-2">
      <div className="bg-white p-8 rounded-[2.5rem] border border-slate-100 flex flex-col items-center shadow-sm relative overflow-hidden">
        <div className="absolute top-4 right-4 text-orange-500 opacity-10">
          <Globe size={120} />
        </div>
        <div className="relative mb-4">
            <div className="w-24 h-24 bg-gradient-to-tr from-orange-400 to-orange-600 rounded-full flex items-center justify-center text-white text-4xl font-black shadow-lg">
              {userName.charAt(0)}
            </div>
            <div className="absolute bottom-0 right-0 bg-slate-900 p-2 rounded-full border-2 border-white">
                <ShieldCheck size={16} className="text-orange-500" />
            </div>
        </div>
        <h2 className="text-2xl font-bold text-slate-900">{userName}</h2>
        <p className="text-slate-400 font-semibold text-sm">Official minnex.in Member</p>
        
        <div className="grid grid-cols-3 w-full gap-4 mt-8">
            <div className="text-center">
                <p className="text-lg font-black text-slate-900">24</p>
                <p className="text-[10px] font-bold text-slate-400 uppercase">Orders</p>
            </div>
            <div className="text-center border-x border-slate-100">
                <p className="text-lg font-black text-slate-900">4.9</p>
                <p className="text-[10px] font-bold text-slate-400 uppercase">Rating</p>
            </div>
            <div className="text-center">
                <p className="text-lg font-black text-slate-900">12k</p>
                <p className="text-[10px] font-bold text-slate-400 uppercase">Points</p>
            </div>
        </div>
      </div>

      <div className="mt-6 space-y-3">
          <div className="bg-white p-4 rounded-2xl flex items-center justify-between border border-slate-100 cursor-pointer">
              <div className="flex items-center gap-3">
                  <div className="p-2 bg-slate-50 rounded-lg text-slate-400"><ExternalLink size={20} /></div>
                  <span className="font-bold text-slate-800 text-sm">Visit Website (minnex.in)</span>
              </div>
              <Globe size={16} className="text-orange-500" />
          </div>
          <div className="bg-white p-4 rounded-2xl flex items-center justify-between border border-slate-100 cursor-pointer">
              <div className="flex items-center gap-3">
                  <div className="p-2 bg-slate-50 rounded-lg text-slate-400"><Clock size={20} /></div>
                  <span className="font-bold text-slate-800 text-sm">Order History</span>
              </div>
              <Store size={16} className="text-slate-300" />
          </div>
      </div>
    </div>
  );
}
